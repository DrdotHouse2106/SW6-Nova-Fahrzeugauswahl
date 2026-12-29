# 1.19.2
- Vehicle bar: background and line now span the full page width instead of ending at the content edge

# 1.19.1
- Category heading: "for <vehicle>" suffix only on product listing categories, not on shop pages such as legal texts

# 1.19.0
- New: **“Fits your …” on the product page.** With a vehicle selected, a green “Fits your 2CV6” or “Fits all vehicles” (universal option) or a yellow “Not listed for your 2CV6” with the vehicles the product is assigned to appears above the add-to-cart button. Products without a vehicle assignment get no notice while they count as universal. Setting “Fits your … notice on the product page” (default on)

# 1.18.0
- New: **products without a vehicle assignment count as universal** (setting, default on). If a product has no option of the filter groups yet – neither a vehicle nor “universal” – it is shown for every selected vehicle: in categories, search, suggestions, cross-selling and product sliders; categories containing such products are no longer hidden. As soon as a vehicle or “universal” is assigned, that assignment applies

# 1.17.0
- New: the vehicle filter now also applies to **cross-selling on the product page** (assigned products and product streams) and to **product sliders in shopping experiences**. Previously parts for other vehicles appeared there although a vehicle was selected. Universal options apply as in categories. Can be switched off via “Also filter cross-selling and product sliders” (default on). “Recently viewed” stays unfiltered

# 1.16.0
- New: interface for other plugins – the vehicle filter can be skipped for a single query via the criteria state `nova-vehicle-filter-skip`, and a filtered query carries the extension `novaVehicleFilter` (`optionId`). Nova Search from 1.16.0 uses this to show results for other models when the selected vehicle has none

# 1.15.0
- Security: the **HTTP cache key** now also only includes the vehicle cookie if it is a known option. Shopware builds this key before the sales channel is known – so far only the UUID format was checked there and every random UUID created a separate page in the HTTP cache. It is now checked against the options of all property groups configured in any sales channel (one cached list, no user input in the cache key), renewed immediately when options or the configured groups change
- Performance: the vehicle list is loaded only once per request (header, footer and category heading share the result)
- Compatibility: `composer.json` now requires Shopware **6.7** (`~6.7.0`) instead of `^6.6` – only 6.7 is tested and used

# 1.14.1
- Licence changed to **MIT** (like all Nova plugins; composer.json already said MIT, the LICENSE file was still GPL-3.0)
- README: contact via GitHub issues

# 1.14.0
- Security/performance: the vehicle cookie is checked against the options of the configured property groups before it is used in the HTTP cache key, menu cache or product filter; random UUIDs no longer create cache entries
- New: "Diagnostic comments in page source" (off by default); status/timing HTML comments only appear when enabled
- Pill tooltip and aria labels use striptags instead of sw_sanitize
- Warm-up task only recalculates entries older than cache lifetime minus 2 hours, without a delete/get gap; one failing vehicle no longer stops the rest
- Invalid IDs in the configuration are ignored
- `?fahrzeug[]=…` no longer returns HTTP 400

# 1.13.0
- More compact bar: "More vehicles" toggle inline at the end of the row on tablet/desktop, slightly tighter pills
- New: strip a word at the end of pill labels (e.g. "Umbau")
- Arrow of the opened "More vehicles" toggle points up

# 1.12.5
- Performance: "only vehicles with products" uses a direct SQL query and is cached (was ~30 s on every uncached page)

# 1.12.4
- Diagnostics: header shows timings of vehicle list and menu filter as HTML comment

# 1.12.3
- Performance: categories with dynamic product groups are checked in the same single query (via product_stream_mapping) instead of one query each

# 1.12.2
- Performance: empty-category check uses a direct SQL query instead of the DAL aggregation (30 s+ per vehicle on large catalogues)
- New: scheduled task pre-computes the check hourly for all vehicles
- New: setting for the cache lifetime in hours (default 24)

# 1.12.1
- Performance: empty-category check uses one aggregation per vehicle (cached 15 min) instead of one query per category

# 1.12.0
- New: collapse filter group 2 behind a "More vehicles" toggle

# 1.11.1
- Vehicle link: redirect to original SEO URL; short names matched at word boundaries when unique

# 1.11.0
- New: select vehicle via link `?fahrzeug=<name|id|alle>` (sets cookie, redirects to clean URL)
- Footer description: part number links were invisible (white footer link color)

# 1.10.1
- Label prefix stripping ignores accents and case
- Footer description rendered as a light card for readability on dark footers

# 1.10.0
- New: "fits all vehicles" option – products with it are shown for every selected vehicle

# 1.9.0
- New: hide categories without products for the selected vehicle in the main and mobile menu

# 1.8.6
- "Only vehicles with products" now checks the option/product assignment directly

# 1.8.5
- Category heading now renders: data is attached to the navigation page instead of the header (rendered as a separate sub-request)

# 1.8.4
- "Only vehicles with products": if the check finds no assignment at all (usually an outdated index), nothing is hidden anymore

# 1.8.3
- New: status HTML comment in the header explaining why the switcher is (not) shown

# 1.8.2
- Fixed: switcher missing when "active sales channels" was decoupled (e.g. empty) on the sales channel level; the global list always counts

# 1.8.1
- Fixed: theme compilation failed after 1.8.0 ("Incompatible units vw and rem")

# 1.8.0
- New: optional category heading including the selected vehicle (e.g. "Spheres for Citroën XM")
- New: CSS class for the vehicle description block (e.g. `nova-fitment`)

# 1.7.1
- New plugin icon in Nova style
- New display name "Nova Vehicle Selector"
- Repository renamed to SW6-Nova-Fahrzeugauswahl
