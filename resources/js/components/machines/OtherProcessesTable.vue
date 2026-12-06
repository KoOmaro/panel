<script setup lang="ts">
import DashTable from '@/components/dash/DashTable.vue';
import DashTd from '@/components/dash/DashTd.vue';
import DashTh from '@/components/dash/DashTh.vue';
import DashTr from '@/components/dash/DashTr.vue';
import CpuBar from '@/components/machines/CpuBar.vue';
import { bytes } from '@/components/machines/serviceFormat';

export type OtherProcesses = {
    cpu: number;
    memUsed: number;
    processes: number;
    at: number;
    top: {
        name: string;
        user: string;
        kernel: boolean;
        cpu: number;
        memUsed: number;
        processes: number;
    }[];
};

defineProps<{ other: OtherProcesses }>();
</script>

<template>
    <section class="flex flex-col gap-3" :aria-label="$t('Other processes')">
        <div class="flex flex-wrap items-baseline gap-2">
            <h2
                class="text-[14px]/5 font-medium tracking-[-0.01em] text-fg-primary"
            >
                {{ $t('Other processes') }}
            </h2>
            <span class="text-[12px]/4 text-fg-muted">{{
                $t(
                    'Not services: started from a login session, cron or the kernel',
                )
            }}</span>
            <span class="grow" />
            <span class="text-[12px]/4 text-fg-muted tabular-nums">{{
                $t(':cpu% CPU and :memory in total', {
                    cpu: String(Math.round(other.cpu)),
                    memory: bytes(other.memUsed),
                })
            }}</span>
        </div>
        <div class="dash-card overflow-hidden">
            <DashTable>
                <template #head>
                    <DashTh icon="terminal-fill" :width="320" first>{{
                        $t('Process')
                    }}</DashTh>
                    <DashTh icon="user-fill" :width="140">{{
                        $t('User')
                    }}</DashTh>
                    <DashTh icon="activity-fill" :width="260">{{
                        $t('CPU')
                    }}</DashTh>
                    <DashTh :width="140">{{ $t('Memory') }}</DashTh>
                    <DashTh fill class="border-r-0!">{{
                        $t('Processes')
                    }}</DashTh>
                </template>
                <DashTr
                    v-for="group in other.top"
                    :key="`${group.user}-${group.name}-${group.kernel}`"
                >
                    <DashTd first>
                        <span
                            v-if="group.kernel"
                            class="font-medium text-fg-primary"
                            >{{ $t('Kernel') }}</span
                        >
                        <span
                            v-else
                            class="max-w-[280px] truncate font-ui-mono text-[12px]/4 text-fg-primary"
                            :title="group.name"
                            >{{ group.name }}</span
                        >
                    </DashTd>
                    <DashTd>{{ group.user || '–' }}</DashTd>
                    <DashTd>
                        <CpuBar
                            :cpu="Math.round(group.cpu)"
                            themed
                            class="min-w-0 grow"
                        />
                    </DashTd>
                    <DashTd>
                        <span class="tabular-nums">{{
                            bytes(group.memUsed)
                        }}</span>
                    </DashTd>
                    <DashTd class="border-r-0!">
                        <span class="tabular-nums">{{ group.processes }}</span>
                    </DashTd>
                </DashTr>
            </DashTable>
        </div>
    </section>
</template>
