<script setup lang="ts">
import { Link } from '@inertiajs/vue3';
import { computed } from 'vue';
import { formatEventTime, formatPrice } from '@/composables/useEventDateTime';
import { eventImageUrl } from '@/lib/eventImages';
import type { EventListItem } from '@/types/events';

const props = defineProps<{ event: EventListItem; big?: boolean }>();

const time = computed(() =>
    formatEventTime(props.event.start_iso, props.event.timezone),
);
const image = computed(() => eventImageUrl(props.event.image_url));
const price = computed(() =>
    formatPrice(props.event.price, props.event.currency),
);
</script>

<template>
    <Link
        :href="`/events/${event.id}`"
        class="group relative flex h-full w-full flex-col justify-end overflow-hidden rounded-lg bg-muted ring-1 ring-border/70 transition-all duration-300 hover:ring-2 hover:ring-brand focus-visible:ring-2 focus-visible:ring-ring focus-visible:outline-none"
    >
        <img
            v-if="image"
            :src="image"
            :alt="event.title"
            loading="lazy"
            class="absolute inset-0 h-full w-full object-cover transition-transform duration-700 group-hover:scale-[1.04]"
        />
        <div
            class="absolute inset-0 bg-gradient-to-t from-black/85 via-black/35 to-transparent"
        ></div>

        <div
            class="relative z-10 flex flex-col gap-1.5 text-white"
            :class="big ? 'p-5 sm:p-6' : 'p-4'"
        >
            <span
                class="flex items-center gap-2 text-[10px] font-semibold tracking-[0.18em] text-white/90 uppercase"
            >
                <span class="inline-block h-px w-5 bg-brand"></span>
                {{ event.category }}
            </span>
            <h3
                class="font-serif leading-tight font-semibold text-white"
                :class="
                    big
                        ? 'line-clamp-3 text-2xl sm:text-3xl'
                        : 'line-clamp-2 text-base'
                "
            >
                {{ event.title }}
            </h3>
            <div
                class="flex flex-wrap items-center gap-x-3 gap-y-1 text-xs text-white/85"
            >
                <span class="font-medium">{{ time.day }} {{ time.month }}</span>
                <span class="min-w-0 truncate">{{ event.location_label }}</span>
                <span
                    class="ml-auto rounded-sm bg-white/15 px-1.5 py-0.5 font-medium backdrop-blur"
                    >{{ price }}</span
                >
            </div>
        </div>
    </Link>
</template>
