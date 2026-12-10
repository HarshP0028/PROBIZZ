# Pro Buizz data intake

Pro Buizz lets you set up categories and subcategories for bills, payroll, spending, and revenue. Every source has starter fields. Each business can add its own fields and confirm its setup before importing data.

## Run the browser interface locally

```powershell
npm.cmd ci
npm.cmd run dev
```

Open `http://127.0.0.1:4173`. Edit any of the four preset category lists, then select **Confirm and continue**. Upload a CSV (`.csv`) or Excel workbook (`.xlsx`) for each source, or choose **Load sample files** for four example CSVs. Use **Map columns** if an export has different headers. Select **Review data** to search, edit, add, exclude, or restore rows for each source. Resolve the active rows’ validation issues and select **Run dashboard**. Your changes apply to the current browser tab and leave your source files intact.

For a workbook with several tabs, use the **Worksheet** menu on the upload card to pick the right tab. A tab named Revenue, Bills, Payroll, or Spending is automatically selected for the corresponding source. You can use the same workbook for all four sources. Put column headings in the first populated row. Imported files are processed in the current browser tab.

After confirming the categories, choose **Download Excel template**. The four worksheets use your confirmed fields and include one example row each. Replace those rows with your own data. Dropdowns list configured categories, subcategories, and choices. The importer checks that each subcategory belongs to its category.

**Salon** is the default business type. Choose **Load salon sample** for three months of sales, stylist pay, facility bills, and itemized product spending at a four-chair salon. Use the same **Chair ID** when you record a sale or direct payroll or product cost. Leave the chair blank for shared supplies. The hourly view uses total chair capacity across all chairs. The sample assumes four chairs open for 200 hours each per month. Select **Classes (iCode)** at setup to load the iCode example.

The iCode sample covers September through November 2026. September uses the data-entry workbook and shows $576 net profit across 35 records. October and November are test months with different tuition, class hours, and shared supplies. The browser processes the files in memory, so refreshing the page starts a new session. Use one currency and record each expense in one source.

### Profit and loss by class

Use a consistent `Class ID` on revenue and direct expenses. Mark off-site classes using `Delivery` on revenue rows. Blank delivery defaults to on-site. Fill in `Hours` once per class for the month, or once per session when using session rows. Payroll with a `Class ID` goes directly to that class. Payroll with `Assigned class` splits the pay row equally across its comma- or pipe-separated class IDs. Otherwise, it uses the instructor listed in `Employees` on revenue rows. Use `|` to separate employee identifiers. Payroll `Record ID` may repeat across employees in a pay run.

Shared bills default to on-site. `Cost Scope` and `Location` control which classes share bills and other general spending. Spending in `Supplies` uses its `Class ID` if provided and is split across all reported classes for the month otherwise. Include a zero-dollar revenue row for an active class with no sales. Unassigned amounts appear separately and remain part of the business totals. The dashboard applies the chosen reporting month to every section.

The class table shows equal and hourly facility bill allocations side by side. Edit **Open hours** to set monthly facility capacity. Hourly facility costs use reported on-site hours, while the business totals include the full facility bill. In September, 108 of 216 open hours are used and $2,400 of facility cost sits in unused capacity.

The profit and loss chart shows combined class results for every uploaded month. Switch between **Equal split** and **Hourly allocation** or select a month for its details. Incomplete months and hourly results without usable hours are labeled in the chart. Hourly class profit reflects the facility costs assigned to classes, with unused capacity shown in the monthly details.

### Forecast and scenarios

From the dashboard, choose **Forecast** and a **3**, **6**, or **12 month** horizon. The default scenario fits a linear trend to monthly totals for each source using up to 12 recent months with entries in all four sources. Gaps retain their calendar spacing. A single complete month uses a flat forecast. Projections start after the latest imported month. Edit the estimated monthly dollar changes to compare a scenario with the historical trend, or use **Use historical trend** to reset. Select a point on either chart or use the month picker to check a projected month’s expenses and profit. The forecast uses total business expenses, including the full facility bill.

## Starter fields

| Source | Fields |
| --- | --- |
| Bills | Bill name or bill ID, date, category, subcategory, recurring, amount, class ID, location, cost scope |
| Payroll | Employee name or employee ID, date, hours, task, downtime hours, overtime hours, amount, optional category and subcategory, class ID, assigned class, hourly rate, location, cost scope |
| Spending | Date, category, subcategory, amount, importance, optional recurring flag, class ID, location, cost scope, description |
| Revenue | Record ID, date, category, subcategory, location, employees, hours, time of day, recurring, amount, class ID, delivery |

Subcategories are optional. An optional record ID is available for bills, payroll, and spending. This identifies a transaction or entry independently of the employee ID or bill reference. Downtime and overtime are recorded separately. The importer stores the entered hours as supplied.

## Try the iCode sample

Run these commands in the project folder.

```powershell
npm.cmd ci
npm.cmd run build
npm.cmd run data -- confirm examples/icode-revenue.draft.json local-data/icode-revenue.v1.json
npm.cmd run data -- preview local-data/icode-revenue.v1.json examples/icode-revenue.csv examples/icode-revenue.mapping.json
npm.cmd run data -- import local-data/icode-revenue.v1.json examples/icode-revenue.csv local-data/icode-revenue-batch.json examples/icode-revenue.mapping.json
```

The sample should show four rows ready to import. The saved batch contains the confirmed configuration and normalized rows. Run `npm.cmd test` to verify the four source types, mapping, and failed-import behavior.

## Set up a source for another business

```powershell
npm.cmd run data -- init bills my_business local-data/bills-draft.json
```

Replace `bills` with `payroll`, `spending`, or `revenue` to start another source. In the draft, add categories and subcategories with a stable `key` and a display `label`. Add fields under `customFields` with a `key`, `label`, `type`, and `required` flag. Supported types are `text`, `date`, `money`, `boolean`, `hours`, `time`, `list`, `number`, and `choice`. A choice field also needs `options`, each with a `key` and `label`. The example draft shows the JSON structure.

Confirm the draft, then preview or import with the confirmed file. Use `revise <confirmed.json> <new-draft.json>` to start the next configuration version while preserving old batch snapshots. Keep category and field keys stable when renaming labels.

CSV headers can match a field's key or label. A mapping file can connect a different heading to a field key, as in the iCode example. Preview lists unused columns and flags missing required fields, invalid values, and duplicate record IDs within the current batch. A batch is saved only when validation succeeds.

On a source worksheet, separate the data from worksheet subtotals with a blank row. The importer recognizes the sample workbook's monthly bill, payroll Hours/Pay, and total monthly supplies sections and excludes those summary rows from transactions.

In CSVs, use `YYYY-MM-DD` dates, `HH:MM` times, and decimal amounts such as `279.00`. In Excel, you can also use date-formatted cells and numeric amounts. Store IDs with leading zeros as text. Use `|` between entries in list fields. Save legacy `.xls` files as `.xlsx` or CSV. To select a named tab in the command-line workflow, append `--sheet "Worksheet name"` to `preview` or `import`.

The command-line workflow saves batches locally. The local browser interface uses the local computer's access and keeps uploads in the current tab. Saved dashboards and shared business workspaces are outside this version.
