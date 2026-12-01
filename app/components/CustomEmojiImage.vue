<script setup lang="ts">
import { DotLottie } from "@lottiefiles/dotlottie-web"

const props = defineProps<{ emojiId: string }>()

const client = new TippisellClient()
const canvas = ref<HTMLCanvasElement | null>(null)
const mediaType = ref<string | null>(null)
const objectUrl = ref<string | null>(null)
let animation: DotLottie | null = null

const repaint = (target: HTMLCanvasElement) => {
    const context = target.getContext("2d")!
    context.globalCompositeOperation = "source-in"
    context.fillStyle = getComputedStyle(target).color
    context.fillRect(0, 0, target.width, target.height)
    context.globalCompositeOperation = "source-over"
}

watch(
    () => props.emojiId,
    async (emojiId) => {
        animation?.destroy()
        animation = null
        if (objectUrl.value) URL.revokeObjectURL(objectUrl.value)
        objectUrl.value = null

        const { blob, needsRepainting } = await client.getCustomEmoji(emojiId)
        mediaType.value = blob.type

        if (blob.type === "application/json") {
            await nextTick()
            animation = new DotLottie({
                canvas: canvas.value!,
                data: await blob.text(),
                autoplay: true,
                loop: true,
                renderConfig: { devicePixelRatio: window.devicePixelRatio },
            })
            if (needsRepainting) {
                animation.addEventListener("render", () =>
                    repaint(canvas.value!),
                )
            }
            return
        }

        objectUrl.value = URL.createObjectURL(blob)
    },
    { immediate: true },
)

onBeforeUnmount(() => {
    animation?.destroy()
    if (objectUrl.value) URL.revokeObjectURL(objectUrl.value)
})
</script>

<template>
    <span class="inline-flex items-center justify-center">
        <canvas
            v-if="mediaType === 'application/json'"
            ref="canvas"
            class="block size-full"
        />
        <video
            v-else-if="mediaType === 'video/webm' && objectUrl"
            :src="objectUrl"
            class="block size-full"
            autoplay
            loop
            muted
            playsinline
        />
        <img
            v-else-if="objectUrl"
            :src="objectUrl"
            class="block size-full"
            alt=""
        />
    </span>
</template>
