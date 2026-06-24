<script setup lang="ts">
import { Head, Link } from '@inertiajs/vue3';
import {
    ArrowUpRight,
    CalendarDays,
    CalendarSearch,
    Clock,
    MapPin,
    Ticket,
} from '@lucide/vue';
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue';
import EditorialTile from '@/components/EditorialTile.vue';
import EventFilters from '@/components/EventFilters.vue';
import type { EventFilterValues } from '@/components/EventFilters.vue';
import { Button } from '@/components/ui/button';
import { Skeleton } from '@/components/ui/skeleton';
import { formatEventTime, formatPrice } from '@/composables/useEventDateTime';
import { eventImageUrl } from '@/lib/eventImages';
import type { CityOption, EventListItem } from '@/types/events';

defineProps<{
    categories: string[];
    cities: CityOption[];
}>();

defineOptions({
    layout: {
        breadcrumbs: [{ title: 'Events · Magazine', href: '/events-visual-1' }],
    },
});

const today = new Date().toISOString().slice(0, 10);
const filters = ref<EventFilterValues>({
    from: today,
    to: '',
    city: '',
    category: '',
});

const rows = ref<EventListItem[]>([]);
const page = ref(0);
const lastPage = ref<number | null>(null);
const total = ref<number | null>(null);
const loading = ref(false);
const hasLoadedOnce = ref(false);

const sentinel = ref<HTMLElement | null>(null);
let observer: IntersectionObserver | null = null;
let debounce: ReturnType<typeof setTimeout> | null = null;

const hasMore = computed(
    () => lastPage.value === null || page.value < lastPage.value,
);

// The first event headlines the issue; the rest flow into the mosaic.
const hero = computed<EventListItem | null>(() => rows.value[0] ?? null);
const mosaic = computed<EventListItem[]>(() => rows.value.slice(1));

const heroTime = computed(() =>
    hero.value
        ? formatEventTime(hero.value.start_iso, hero.value.timezone)
        : null,
);
const heroImage = computed(() =>
    hero.value ? eventImageUrl(hero.value.image_url) : null,
);

const dateline = new Intl.DateTimeFormat('en-US', {
    weekday: 'long',
    month: 'long',
    day: 'numeric',
    year: 'numeric',
}).format(new Date());

// A repeating editorial rhythm: every 6th tile is a tall feature, with a wide
// tile mid-run. `grid-flow-dense` backfills the gaps these spans create.
function tileSpan(index: number): string {
    const slot = index % 6;

    if (slot === 0) {
        return 'col-span-2 row-span-2';
    }

    if (slot === 3) {
        return 'col-span-2';
    }

    return '';
}

async function loadMore() {
    if (loading.value || !hasMore.value) {
        return;
    }

    loading.value = true;

    const params = new URLSearchParams({ page: String(page.value + 1) });

    if (filters.value.from) {
        params.set('from', filters.value.from);
    }

    if (filters.value.to) {
        params.set('to', filters.value.to);
    }

    if (filters.value.city) {
        params.set('city', filters.value.city);
    }

    if (filters.value.category) {
        params.set('category', filters.value.category);
    }

    try {
        const response = await fetch(`/events/grid?${params.toString()}`, {
            headers: { Accept: 'application/json' },
        });
        const payload = await response.json();
        rows.value.push(...payload.data);
        page.value = payload.current_page;
        lastPage.value = payload.last_page;
        total.value = payload.total;
        hasLoadedOnce.value = true;
    } finally {
        loading.value = false;
    }
}

function reload() {
    rows.value = [];
    page.value = 0;
    lastPage.value = null;
    total.value = null;
    hasLoadedOnce.value = false;
    loadMore();
}

watch(
    filters,
    () => {
        if (debounce) {
            clearTimeout(debounce);
        }

        debounce = setTimeout(reload, 300);
    },
    { deep: true },
);

onMounted(() => {
    observer = new IntersectionObserver(
        (entries) => {
            if (entries[0]?.isIntersecting) {
                loadMore();
            }
        },
        { rootMargin: '700px' },
    );

    if (sentinel.value) {
        observer.observe(sentinel.value);
    }

    loadMore();
});

onBeforeUnmount(() => {
    observer?.disconnect();

    if (debounce) {
        clearTimeout(debounce);
    }
});
</script>

<template>
    <Head title="Events · Magazine" />

    <div class="mx-auto flex w-full max-w-7xl flex-col gap-7 p-4 sm:p-6">
        <!-- Masthead -->
        <header
            class="flex flex-col gap-4 border-b-2 border-foreground pb-4 sm:flex-row sm:items-end sm:justify-between"
        >
            <div class="flex flex-col gap-1">
                <span
                    class="text-[11px] font-semibold tracking-[0.3em] text-brand uppercase"
                >
                    The Lineup · Issue No. 02
                </span>
                <h1
                    class="font-serif text-4xl leading-none font-black tracking-tight sm:text-5xl"
                >
                    Events Dispatch
                </h1>
            </div>
            <div
                class="flex flex-col gap-0.5 text-sm text-muted-foreground sm:items-end"
            >
                <span>{{ dateline }}</span>
                <span v-if="total !== null" class="font-medium text-foreground">
                    {{ total.toLocaleString() }} events in print
                </span>
                <span v-else>Composing this issue…</span>
            </div>
        </header>

        <EventFilters
            v-model="filters"
            :categories="categories"
            :cities="cities"
        />

        <!-- Hero feature -->
        <section
            v-if="hero && heroTime"
            class="grid items-stretch gap-6 lg:grid-cols-5"
        >
            <Link
                :href="`/events/${hero.id}`"
                class="group relative col-span-1 flex h-72 items-end overflow-hidden rounded-2xl bg-muted ring-1 ring-border/70 sm:h-96 lg:col-span-3 lg:h-[30rem]"
            >
                <img
                    v-if="heroImage"
                    :src="heroImage"
                    :alt="hero.title"
                    class="absolute inset-0 h-full w-full object-cover transition-transform duration-700 group-hover:scale-[1.03]"
                />
                <div
                    class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"
                ></div>
                <div class="relative z-10 flex flex-col gap-2 p-6 text-white">
                    <span
                        class="flex items-center gap-2 text-[11px] font-semibold tracking-[0.2em] uppercase"
                    >
                        <span class="inline-block h-px w-6 bg-brand"></span>
                        {{ hero.category }}
                    </span>
                    <h2
                        class="max-w-2xl font-serif text-3xl leading-tight font-semibold sm:text-4xl"
                    >
                        {{ hero.title }}
                    </h2>
                </div>
            </Link>

            <div
                class="col-span-1 flex flex-col justify-center gap-5 lg:col-span-2 lg:border-l lg:border-border lg:pl-8"
            >
                <span
                    class="text-[11px] font-semibold tracking-[0.2em] text-brand uppercase"
                    >In the spotlight</span
                >
                <Link
                    :href="`/events/${hero.id}`"
                    class="font-serif text-2xl leading-snug font-semibold tracking-tight transition-colors hover:text-brand sm:text-3xl"
                >
                    {{ hero.title }}
                </Link>

                <dl class="flex flex-col divide-y divide-border border-y">
                    <div class="flex items-start gap-3 py-3">
                        <CalendarDays
                            class="mt-0.5 size-4 shrink-0 text-brand"
                        />
                        <div class="text-sm">
                            <p class="font-medium">{{ heroTime.eventLabel }}</p>
                            <p
                                v-if="heroTime.localLabel"
                                class="mt-0.5 flex items-center gap-1 text-xs text-muted-foreground"
                            >
                                <Clock class="size-3" /> Your time:
                                {{ heroTime.localLabel }}
                            </p>
                        </div>
                    </div>
                    <div class="flex items-start gap-3 py-3">
                        <MapPin class="mt-0.5 size-4 shrink-0 text-brand" />
                        <div class="text-sm">
                            <p class="font-medium">
                                {{ hero.venue ?? 'Venue to be announced' }}
                            </p>
                            <p class="text-xs text-muted-foreground">
                                {{ hero.location_label }}
                            </p>
                        </div>
                    </div>
                    <div class="flex items-center gap-3 py-3">
                        <Ticket class="size-4 shrink-0 text-brand" />
                        <p class="text-sm font-medium">
                            {{ formatPrice(hero.price, hero.currency) }}
                        </p>
                    </div>
                </dl>

                <Button as-child class="w-fit">
                    <Link :href="`/events/${hero.id}`">
                        Read the full billing
                        <ArrowUpRight class="size-4" />
                    </Link>
                </Button>
            </div>
        </section>

        <!-- Mosaic -->
        <section
            v-if="mosaic.length"
            class="grid grid-flow-row-dense auto-rows-[11rem] grid-cols-2 gap-4 sm:grid-cols-3 lg:grid-cols-4"
        >
            <div
                v-for="(event, i) in mosaic"
                :key="event.id"
                class="animate-in duration-500 fill-mode-both fade-in slide-in-from-bottom-2"
                :class="tileSpan(i)"
                :style="{ animationDelay: `${(i % 12) * 35}ms` }"
            >
                <EditorialTile :event="event" :big="i % 6 === 0" />
            </div>
        </section>

        <!-- Loading skeletons -->
        <div
            v-if="loading"
            class="grid auto-rows-[11rem] grid-cols-2 gap-4 sm:grid-cols-3 lg:grid-cols-4"
        >
            <Skeleton
                v-for="n in 8"
                :key="`s${n}`"
                class="h-full w-full rounded-lg"
                :class="n === 1 ? 'col-span-2 row-span-2' : ''"
            />
        </div>

        <!-- Empty state -->
        <div
            v-if="!loading && hasLoadedOnce && rows.length === 0"
            class="flex flex-col items-center gap-2 rounded-xl border border-dashed py-20 text-center text-muted-foreground"
        >
            <CalendarSearch class="size-8" />
            <p class="font-serif text-lg">Nothing in this edition.</p>
            <p class="text-sm">Try widening your dates or clearing filters.</p>
        </div>

        <div ref="sentinel" class="h-px"></div>
    </div>
</template>
