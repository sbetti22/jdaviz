<template>
  <div class="plugin-table-component" v-if="show_if_empty || items.length">
    <j-flex-row style="margin: 0px 0px -8px 0px !important">
      <div class="row-select">
        <v-select
          variant="underlined"
          class="no-hint"
          v-model="headers_visible"
          :items="headers_avail"
          @change="$emit('update:headers_visible', $event)"
          label="Columns"
          multiple
        >
        <template v-slot:selection="{ item, index }">
          <span
            v-if="index === 0"
            class="grey--text text-caption"
          >
            ({{ headers_visible.length}}/{{  headers_avail.length }} selected)
          </span>
        </template>
        <template v-slot:prepend-item>
          <v-list-item
            ripple
            @mousedown.prevent
            @click="() => {if (headers_visible.length < headers_avail.length) { headers_visible = headers_avail} else {headers_visible = []}}"
          >
            <v-list-item-action>
 <v-icon>
                {{ headers_visible.length == headers_avail.length ? 'mdi-close-box' : headers_visible.length ? 'mdi-minus-box' : 'mdi-checkbox-blank-outline' }}
              </v-icon>
            </v-list-item-action>
            <div class="v-list-item-content">
              <v-list-item-title>
                {{ headers_visible.length < headers_avail.length ? "Select All" : "Clear All" }}
              </v-list-item-title>
            </div>
          </v-list-item>
          <v-divider class="mt-2"></v-divider>
        </template>
        </v-select>
      </div>
      <div style="line-height: 64px; width: 32px" class="only-show-in-tray">
        <j-plugin-popout :popout_button="popout_button"></j-plugin-popout>
      </div>
    </j-flex-row>

   <v-select
      v-if="show_search"
      ref="filter_trigger"
      :items="[]"
      :model-value="active_filter_count ? `${active_filter_count} active` : null"
      :label="filter_label"
      :menu-props="{ closeOnContentClick: false, width: filter_menu_width || undefined }"
      menu-icon="mdi-menu-down"
      density="compact"
      variant="underlined"
      hide-details
      class="row-select filter-menu-trigger"
      @click="() => { $nextTick(() => { const element = $refs.filter_trigger.$el; filter_menu_width = element.offsetWidth || 0; }); }"
    >
      <template #no-data></template>
      <template #prepend-item>
        <v-card class="filter-menu-popup">
          <j-flex-row class="column-filter-row">
            <div class="column-filter-label">{{ filter_label }}</div>
            <template v-for="header in headers_visible_sorted" :key="header">
              <v-select
                v-if="!is_range_column(header)"
                :model-value="column_filters[header]"
                :items="column_values(header)"
                item-title="title"
                item-value="value"
                :label="header"
                tabindex="-1"
                density="compact"
                variant="underlined"
                clearable
                hide-details
                multiple
                chips
                @update:model-value="column_filters = update_column_filter(header, $event)"
              ></v-select>
            </template>
            <v-menu
              v-for="header in headers_visible_sorted.filter(is_range_column)"
              :key="`${header}-range`"
              :close-on-content-click="false"
            >
              <template #activator="{ props }">
                <v-text-field
                  v-bind="props"
                  :label="header"
                  tabindex="-1"
                  :model-value="range_filter_active(header) ? range_display(header) : ''"
                  density="compact"
                  variant="underlined"
                  readonly
                  hide-details
                  class="range-filter-trigger"
                >
                  <template #append-inner>
                    <v-icon
                      v-if="range_filter_active(header)"
                      @mousedown.prevent
                      @click.stop="column_filters = update_column_filter(header, null)"
                    >mdi-close-circle</v-icon>
                    <v-icon>mdi-menu-down</v-icon>
                  </template>
                </v-text-field>
              </template>
              <v-card class="range-filter-popup">
                <div class="numeric-filter-label">{{ header }}</div>
                <v-range-slider
                  :model-value="range_value(header)"
                  :min="column_min(header)"
                  :max="column_max(header)"
                  :step="column_step(header)"
                  density="compact"
                  hide-details
                  @update:model-value="column_filters = update_range_filter(header, $event)"
                ></v-range-slider>
                <div class="range-filter-inputs">
                  <v-text-field
                    :model-value="range_input_value(header, 0)"
                    :type="is_date_column(header) ? 'datetime-local' : 'number'"
                    density="compact"
                    variant="underlined"
                    hide-details
                    @update:model-value="column_filters = update_range_input(header, 0, $event)"
                  ></v-text-field>
                  <v-text-field
                    :model-value="range_input_value(header, 1)"
                    :type="is_date_column(header) ? 'datetime-local' : 'number'"
                    density="compact"
                    variant="underlined"
                    hide-details
                    @update:model-value="column_filters = update_range_input(header, 1, $event)"
                  ></v-text-field>
                </div>
              </v-card>
            </v-menu>
          </j-flex-row>
        </v-card>
      </template>
    </v-select>

    <j-flex-row style="margin: 0px 0px 8px 0px !important">
      <component
        :is="server_pagination ? 'v-data-table-server' : 'v-data-table'"
        v-bind="server_pagination ? server_table_props : {}"
        density="compact"
        :headers="headers_visible_sorted.map(item => {return {'title': item, 'key': item}})"
        :items="filtered_items"
        :item-value="item_key"
        :show-select="show_rowselect"
        :select-strategy="multiselect ? 'page' : 'single'"
        return-object
        v-model="selected_rows"
        @update:options="table_options = $event"
        class="elevation-1 width-100"
      ></component>
    </j-flex-row>

    <j-flex-row v-if="enable_clear && clear_table && items.length" justify="end">
      <plugin-action-button
        :results_isolated_to_plugin="true"
        @click="clear_table"
        >{{ clear_btn_lbl }}
      </plugin-action-button>
    </j-flex-row>

    <div style="margin-left: 14px; margin-right: 14px; padding-bottom: 8px">
      <plugin-loaders-panel
        v-if="loader_items && loader_items.length > 0"
        v-model:loader_panel_ind="loader_panel_ind"
        :loader_items="loader_items"
        v-model:loader_selected="loader_selected"
        :api_hints_enabled="api_hints_enabled"
        :api_hints_obj="api_hints_obj"
        title="Load Table into App"
        :hide_resolver="true"
      ></plugin-loaders-panel>
    </div>
  </div>
</template>

<script>
const RANGE_COLUMNS = new Set([
  'targ_ra', 'targ_dec', 'date_obs', 'duration', 'ang_sep',
  'sci_ra', 'sci_dec', 'sci_actual_duration', 'publicReleaseDate',
  'sci_stop_time', 'sci_start_time', 'sci_release_date'
]);
const DATE_COLUMNS = new Set([
  'date_obs', 'sci_stop_time', 'sci_start_time', 'sci_release_date', 'publicReleaseDate'
]);

export default {
  data() {
    return {
      filter_menu_width: 0
    };
  },
  computed: {
    headers_visible_sorted() {
      return this.headers_avail.filter(item => this.headers_visible.indexOf(item) !== -1);
    },
    server_table_props() {
      return {
        itemsLength: this.server_items_length,
        page: this.table_options.page,
        itemsPerPage: this.table_options.itemsPerPage,
        disableSort: true
      };
    },
    active_filter_count() {
      return Object.keys(this.column_filters || {}).length;
    },
    filtered_items() {
      const filters = this.column_filters || {};
      return this.items.filter(item =>
        Object.entries(filters).every(([header, value]) => {
          if (value === null || value === undefined) return true;
          if (value && typeof value === 'object' && !Array.isArray(value) &&
              'min' in value && 'max' in value) {
            const item_value = this.range_item_value(header, item[header]);
            return item_value !== null &&
              item_value >= value.min && item_value <= value.max;
          }
          if (Array.isArray(value)) {
            return value.includes(JSON.stringify(item[header]));
          }
          return JSON.stringify(item[header]) === value;
        })
      );
    },
  },
  methods: {
    is_date_column(header) {
      return DATE_COLUMNS.has(header);
    },
    column_values(header) {
      if (this.filter_choices?.[header]) {
        return [...this.filter_choices[header]].sort((a, b) =>
          a.title.localeCompare(b.title, undefined, {numeric: true})
        );
      }
      const values = new Map();
      this.items.forEach(item => {
        const value = item[header];
        const key = JSON.stringify(value);
        if (!values.has(key)) {
          values.set(key, {
            title: value === null ? 'null' : String(value),
            value: key
          });
        }
      });
      return Array.from(values.values()).sort((a, b) =>
        a.title.localeCompare(b.title, undefined, {numeric: true})
      );
    },
    range_item_value(header, value) {
      if (value === null || value === undefined ||
          (typeof value === 'string' && value.trim() === '')) return null;
      const number = this.parse_range_number(header, value);
      return Number.isFinite(number) ? number : null;
    },
    parse_range_number(header, value) {
      return DATE_COLUMNS.has(header) && typeof value === 'string'
        ? Date.parse(value) / 1000
        : Number(value);
    },
    numeric_values(header) {
      return this.items.map(item => this.range_item_value(header, item[header]))
        .filter(value => value !== null);
    },
    is_range_column(header) {
      return RANGE_COLUMNS.has(header) && this.numeric_values(header).length > 0;
    },
    column_min(header) {
      return Math.min(...this.numeric_values(header));
    },
    column_max(header) {
      return Math.max(...this.numeric_values(header));
    },
    column_step(header) {
      if (DATE_COLUMNS.has(header)) return 1;
      return this.numeric_values(header).every(value => Number.isInteger(value)) ? 1 : 0.01;
    },
    range_value(header) {
      const filter = this.range_filter(header);
      if (filter) {
        return [filter.min, filter.max];
      }
      return [this.column_min(header), this.column_max(header)];
    },
    range_input_value(header, index) {
      const value = this.range_value(header)[index];
      if (!DATE_COLUMNS.has(header)) return value;
      const date = new Date(value * 1000);
      const pad = number => String(number).padStart(2, '0');
      return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}` +
        `T${pad(date.getHours())}:${pad(date.getMinutes())}:${pad(date.getSeconds())}`;
    },
    range_display(header) {
      const range = this.range_value(header);
      const format = value => {
        return DATE_COLUMNS.has(header)
          ? new Date(value * 1000).toLocaleString()
          : String(value);
      };
      return `${format(range[0])} – ${format(range[1])}`;
    },
    range_filter_active(header) {
      return this.range_filter(header) !== null;
    },
    range_filter(header) {
      const filter = this.column_filters[header];
      return filter && typeof filter === 'object' && !Array.isArray(filter) &&
        'min' in filter && 'max' in filter ? filter : null;
    },
    update_range_filter(header, value) {
      const filters = {...this.column_filters};
      const min = this.column_min(header);
      const max = this.column_max(header);
      if (value[0] <= min && value[1] >= max) {
        delete filters[header];
      } else {
        filters[header] = {min: value[0], max: value[1]};
      }
      return filters;
    },
    update_range_input(header, index, value) {
      const range = [...this.range_value(header)];
      const number = this.parse_range_number(header, value);
      if (value === '' || value === null || value === undefined ||
          !Number.isFinite(number)) {
        return {...this.column_filters};
      }
      range[index] = number;
      if (range[0] > range[1]) {
        range[index === 0 ? 1 : 0] = number;
      }
      return this.update_range_filter(header, range);
    },
    update_column_filter(header, value) {
      const filters = {...this.column_filters};
      if (value === null || value === undefined ||
          (Array.isArray(value) && value.length === 0)) {
        delete filters[header];
      } else {
        filters[header] = value;
      }
      return filters;
    },
  }
};
</script>


<style scoped>
  .v-data-table {
    width: 100% !important
  }

  .only-show-in-tray {
    display: none;
  }
  .tray-plugin .only-show-in-tray {
    display: inline-block;
  }

  .row-select {
    width: 100%;
  }
  .column-filter-row {
    padding: 12px;
    flex-wrap: wrap;
    gap: 8px;
    margin: 0px 0px 8px 0px !important;
  }
  .column-filter-label {
    line-height: 40px;
    font-size: 0.875rem;
    font-weight: 500;
  }
  .column-filter-row .v-select {
    width: 180px;
    max-width: 100%;
  }
  .filter-menu-trigger {
    width: 100%;
    max-width: none;
    margin: 0px 0px 8px 0px;
  }
  .filter-menu-popup {
    width: 100%;
    max-width: calc(100vw - 24px);
  }
  .range-filter-trigger {
    width: 180px;
    max-width: 100%;
  }
  .range-filter-popup {
    width: 360px;
    max-width: calc(100vw - 24px);
    padding: 12px;
  }
  .range-filter-inputs {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }
  .numeric-filter-label {
    font-size: 0.875rem;
    font-weight: 500;
  }
  .tray-plugin .row-select {
    width: calc(100% - 40px)
  }

  .plugin-table-component {
    margin: 12px;
  }
  .tray-plugin .plugin-table-component {
    margin: 0px -12px 0px -12px;
    overflow-x: hidden;
  }

</style>
