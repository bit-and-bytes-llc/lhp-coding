<script setup lang="ts">
import { Head, Link } from '@inertiajs/vue3';
import {
    CalendarDays,
    ChevronLeft,
    ChevronRight,
    Clock,
    MapPin,
} from '@lucide/vue';
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue';
import EventFilters from '@/components/EventFilters.vue';
import type { EventFilterValues } from '@/components/EventFilters.vue';
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';
import { Spinner } from '@/components/ui/spinner';
import { formatPrice } from '@/composables/useEventDateTime';
import { eventImageUrl } from '@/lib/eventImages';
import type { CityOption, EventListItem } from '@/types/events';

defineProps<{
    categories: string[];
    cities: CityOption[];
}>();

defineOptions({
    layout: {
        breadcrumbs: [{ title: 'Events · Calendar', href: '/events-visual-2' }],
    },
});

const filters = ref<EventFilterValues>({
    from: '',
    to: '',
    city: '',
    category: '',
});

const events = ref<EventListItem[]>([]);
const loading = ref(false);
const capped = ref(false);

const WEEKDAYS = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'];

const now = new Date();
// `cursor` is the first day of the visible month (local).
const cursor = ref(new Date(now.getFullYear(), now.getMonth(), 1));

function pad(n: number): string {
    return String(n).padStart(2, '0');
}

/** Local Y-M-D string (no timezone shift), used to key calendar cells. */
function isoOf(d: Date): string {
    return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;
}

const todayIso = isoOf(now);
const selectedDate = ref(todayIso);

const monthParam = computed(
    () => `${cursor.value.getFullYear()}-${pad(cursor.value.getMonth() + 1)}`,
);

const monthLabel = computed(() =>
    new Intl.DateTimeFormat('en-US', {
        month: 'long',
        year: 'numeric',
    }).format(cursor.value),
);

/** Short event-local time, e.g. "8:00 PM", for chips and the agenda. */
function shortTime(event: EventListItem): string {
    if (!event.start_iso) {
        return '—';
    }

    return new Intl.DateTimeFormat('en-US', {
        hour: 'numeric',
        minute: '2-digit',
        timeZone: event.timezone,
    }).format(new Date(event.start_iso));
}

/** The event's own local calendar date — what bucket/cell it belongs to. */
function eventDateKey(event: EventListItem): string {
    if (!event.start_iso) {
        return '';
    }

    return new Intl.DateTimeFormat('en-CA', {
        timeZone: event.timezone,
    }).format(new Date(event.start_iso));
}

const eventsByDate = computed(() => {
    const map = new Map<string, EventListItem[]>();

    for (const event of events.value) {
        const key = eventDateKey(event);

        if (!key) {
            continue;
        }

        const list = map.get(key);

        if (list) {
            list.push(event);
        } else {
            map.set(key, [event]);
        }
    }

    for (const list of map.values()) {
        list.sort((a, b) =>
            (a.start_iso ?? '').localeCompare(b.start_iso ?? ''),
        );
    }

    return map;
});

interface Cell {
    date: Date;
    iso: string;
    day: number;
    inMonth: boolean;
    isToday: boolean;
    events: EventListItem[];
}

const cells = computed<Cell[]>(() => {
    const year = cursor.value.getFullYear();
    const month = cursor.value.getMonth();
    const startOffset = new Date(year, month, 1).getDay();
    const out: Cell[] = [];

    for (let i = 0; i < 42; i++) {
        const d = new Date(year, month, 1 - startOffset + i);
        const iso = isoOf(d);
        out.push({
            date: d,
            iso,
            day: d.getDate(),
            inMonth: d.getMonth() === month,
            isToday: iso === todayIso,
            events: eventsByDate.value.get(iso) ?? [],
        });
    }

    return out;
});

const selectedEvents = computed(
    () => eventsByDate.value.get(selectedDate.value) ?? [],
);

const selectedLabel = computed(() => {
    const [y, m, d] = selectedDate.value.split('-').map(Number);

    return new Intl.DateTimeFormat('en-US', {
        weekday: 'long',
        month: 'long',
        day: 'numeric',
    }).format(new Date(y, m - 1, d));
});

async function loadMonth() {
    loading.value = true;
    const params = new URLSearchParams({ month: monthParam.value });

    if (filters.value.city) {
        params.set('city', filters.value.city);
    }

    if (filters.value.category) {
        params.set('category', filters.value.category);
    }

    try {
        const res = await fetch(`/events/calendar?${params.toString()}`, {
            headers: { Accept: 'application/json' },
        });
        const payload = await res.json();
        events.value = payload.data;
        capped.value = payload.capped;

        // Keep a sensible day selected: today if it's in view with events,
        // otherwise the first day in the month that has any.
        if (!eventsByDate.value.get(selectedDate.value)?.length) {
            const firstWithEvents = cells.value.find(
                (c) => c.inMonth && c.events.length > 0,
            );
            selectedDate.value =
                firstWithEvents?.iso ??
                isoOf(
                    new Date(
                        cursor.value.getFullYear(),
                        cursor.value.getMonth(),
                        1,
                    ),
                );
        }
    } finally {
        loading.value = false;
    }
}

function shiftMonth(delta: number) {
    cursor.value = new Date(
        cursor.value.getFullYear(),
        cursor.value.getMonth() + delta,
        1,
    );
}

function goToday() {
    cursor.value = new Date(now.getFullYear(), now.getMonth(), 1);
    selectedDate.value = todayIso;
}

function selectCell(cell: Cell) {
    if (!cell.inMonth) {
        cursor.value = new Date(
            cell.date.getFullYear(),
            cell.date.getMonth(),
            1,
        );
    }

    selectedDate.value = cell.iso;
}

let debounce: ReturnType<typeof setTimeout> | null = null;
watch(
    [monthParam, () => filters.value.city, () => filters.value.category],
    () => {
        if (debounce) {
            clearTimeout(debounce);
        }

        debounce = setTimeout(loadMonth, 200);
    },
);

onMounted(loadMonth);
onBeforeUnmount(() => {
    if (debounce) {
        clearTimeout(debounce);
    }
});
</script>

<template>
    <Head title="Events · Calendar" />

    <div class="flex flex-col gap-5 p-4 sm:p-6">
        <header class="flex flex-col gap-1">
            <h1 class="font-serif text-3xl font-bold tracking-tight">
                The calendar
            </h1>
            <p class="text-sm text-muted-foreground">
                Browse what's on, month by month. Pick a day to see the full
                bill.
                <span v-if="capped" class="text-brand">
                    Showing the first 800 this month — narrow by category or
                    city for the rest.</span
                >
            </p>
        </header>

        <EventFilters
            v-model="filters"
            :categories="categories"
            :cities="cities"
            hide-dates
        />

        <div class="grid gap-5 lg:grid-cols-[1fr_360px]">
            <!-- Calendar -->
            <div class="flex flex-col gap-4">
                <div class="flex items-center justify-between gap-3">
                    <div class="flex items-center gap-2">
                        <h2
                            class="font-serif text-2xl font-semibold tracking-tight"
                        >
                            {{ monthLabel }}
                        </h2>
                        <Spinner v-if="loading" class="size-4 text-brand" />
                    </div>
                    <div class="flex items-center gap-1.5">
                        <Button variant="outline" size="sm" @click="goToday"
                            >Today</Button
                        >
                        <Button
                            variant="outline"
                            size="icon"
                            class="size-9"
                            aria-label="Previous month"
                            @click="shiftMonth(-1)"
                        >
                            <ChevronLeft class="size-4" />
                        </Button>
                        <Button
                            variant="outline"
                            size="icon"
                            class="size-9"
                            aria-label="Next month"
                            @click="shiftMonth(1)"
                        >
                            <ChevronRight class="size-4" />
                        </Button>
                    </div>
                </div>

                <div
                    class="overflow-hidden rounded-xl border bg-card shadow-sm"
                >
                    <!-- Weekday header -->
                    <div
                        class="grid grid-cols-7 border-b bg-muted/40 text-center text-[11px] font-semibold tracking-wide text-muted-foreground uppercase"
                    >
                        <div v-for="day in WEEKDAYS" :key="day" class="py-2">
                            <span class="sm:hidden">{{ day[0] }}</span>
                            <span class="hidden sm:inline">{{ day }}</span>
                        </div>
                    </div>

                    <!-- Day grid -->
                    <div class="grid grid-cols-7">
                        <button
                            v-for="cell in cells"
                            :key="cell.iso"
                            type="button"
                            class="flex min-h-[5rem] flex-col gap-1 border-r border-b p-1.5 text-left transition-colors last:border-r-0 sm:min-h-[7rem] [&:nth-child(7n)]:border-r-0"
                            :class="[
                                cell.inMonth
                                    ? 'hover:bg-accent/60'
                                    : 'bg-muted/30 text-muted-foreground/60',
                                selectedDate === cell.iso
                                    ? 'bg-brand/10 ring-1 ring-brand ring-inset'
                                    : '',
                            ]"
                            @click="selectCell(cell)"
                        >
                            <span
                                class="flex items-center justify-between text-xs font-medium"
                            >
                                <span
                                    class="flex size-5 items-center justify-center rounded-full"
                                    :class="
                                        cell.isToday
                                            ? 'bg-brand font-semibold text-brand-foreground'
                                            : ''
                                    "
                                    >{{ cell.day }}</span
                                >
                                <span
                                    v-if="cell.events.length"
                                    class="text-[10px] font-semibold text-brand"
                                    >{{ cell.events.length }}</span
                                >
                            </span>

                            <span class="hidden flex-col gap-0.5 sm:flex">
                                <span
                                    v-for="event in cell.events.slice(0, 2)"
                                    :key="event.id"
                                    class="truncate rounded-sm bg-brand/10 px-1 py-0.5 text-[10px] leading-tight text-foreground"
                                >
                                    <span class="font-semibold text-brand">{{
                                        shortTime(event)
                                    }}</span>
                                    {{ event.title }}
                                </span>
                                <span
                                    v-if="cell.events.length > 2"
                                    class="px-1 text-[10px] text-muted-foreground"
                                    >+{{ cell.events.length - 2 }} more</span
                                >
                            </span>

                            <!-- Mobile: a dot row instead of chips -->
                            <span
                                v-if="cell.events.length"
                                class="mt-auto flex gap-0.5 sm:hidden"
                            >
                                <span
                                    v-for="n in Math.min(cell.events.length, 3)"
                                    :key="n"
                                    class="size-1 rounded-full bg-brand"
                                ></span>
                            </span>
                        </button>
                    </div>
                </div>
            </div>

            <!-- Day agenda -->
            <aside
                class="flex max-h-[40rem] flex-col overflow-hidden rounded-xl border bg-card lg:sticky lg:top-4"
            >
                <div class="border-b bg-muted/40 px-4 py-3">
                    <p
                        class="flex items-center gap-1.5 text-xs font-medium tracking-wide text-brand uppercase"
                    >
                        <CalendarDays class="size-3.5" /> Selected day
                    </p>
                    <div class="mt-0.5 flex items-baseline justify-between">
                        <h3 class="font-serif text-lg font-semibold">
                            {{ selectedLabel }}
                        </h3>
                        <Badge variant="secondary">{{
                            selectedEvents.length
                        }}</Badge>
                    </div>
                </div>

                <ul class="flex-1 divide-y overflow-y-auto">
                    <li v-for="event in selectedEvents" :key="event.id">
                        <Link
                            :href="`/events/${event.id}`"
                            class="flex gap-3 p-3 transition-colors hover:bg-accent"
                        >
                            <img
                                v-if="eventImageUrl(event.image_url)"
                                :src="
                                    eventImageUrl(event.image_url) ?? undefined
                                "
                                alt=""
                                loading="lazy"
                                class="size-16 shrink-0 rounded-md object-cover"
                            />
                            <div class="flex min-w-0 flex-col gap-0.5">
                                <span
                                    class="flex items-center gap-1.5 text-xs font-semibold text-brand"
                                >
                                    <Clock class="size-3" />
                                    {{ shortTime(event) }}
                                </span>
                                <p
                                    class="line-clamp-2 text-sm leading-snug font-medium"
                                >
                                    {{ event.title }}
                                </p>
                                <p
                                    class="flex items-center gap-1 truncate text-xs text-muted-foreground"
                                >
                                    <MapPin class="size-3 shrink-0" />
                                    {{ event.location_label }}
                                </p>
                                <span class="text-xs text-muted-foreground">{{
                                    formatPrice(event.price, event.currency)
                                }}</span>
                            </div>
                        </Link>
                    </li>
                    <li
                        v-if="selectedEvents.length === 0"
                        class="flex flex-col items-center gap-2 p-8 text-center text-sm text-muted-foreground"
                    >
                        <CalendarDays class="size-7 opacity-50" />
                        Nothing scheduled this day.
                    </li>
                </ul>
            </aside>
        </div>
    </div>
</template>
