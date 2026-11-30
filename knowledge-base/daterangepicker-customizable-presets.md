---
title: Create a Customizable Date-Time Range Picker with Presets in UI for ASP.NET AJAX
description: Learn how to combine a RadDateRangePicker, two RadDateTimePicker controls and a customizable popup footer to create a Date-Time Range Picker with presets.
type: how-to
page_title: How to Create a Customizable Date-Time Range Picker with Presets in ASP.NET AJAX
meta_title: Customizable Date-Time Range Picker with Presets in ASP.NET AJAX
slug: daterangepicker-customizable-presets
tags: asp.net ajax, datetime picker, date range picker, presets
res_type: kb
ticketid: 1720852
---

## Environment

| Product | Version |
| --- | --- |
| UI for ASP.NET AJAX | 2026.3.812 |

## Description

The UI for ASP.NET AJAX suite does not include a single Date-Time Range Picker control that combines date ranges, time values and presets. You can build this functionality by composing the existing controls:

- Use a **RadDateRangePicker** with a two-month calendar for the date range.
- Use the **FooterTemplate** of the embedded calendar to render the preset buttons and an **Update** button inside the popup.
- Use two **RadDateTimePicker** controls for the final start and end date-time values.
- Keep the selected range in a pending client-side state until the user selects **Update**.

This approach lets you customize the preset list and the range calculations without modifying the Telerik controls.

## Solution

### 1. Add the controls to the page

The following markup creates the date range picker, places the presets and the Update button in the calendar popup, and adds the two date-time outputs.

The `onmousedown` and `onclick` handlers prevent preset clicks from being treated as clicks outside the popup. As a result, selecting a preset changes the calendar selection but keeps the popup open.

````ASP.NET
<%@ Register TagPrefix="telerik" Namespace="Telerik.Web.UI" Assembly="Telerik.Web.UI" %>

<asp:Content ID="Content1" ContentPlaceHolderID="head" runat="Server">
    <script src="scripts.js" type="text/javascript"></script>
</asp:Content>

<asp:Content ID="Content2" ContentPlaceHolderID="ContentPlaceholder1" runat="Server">
    <telerik:RadCodeBlock runat="server">
        <script type="text/javascript">
            function pageLoad() {
                demo.initialize(
                    $find("<%= RadDateRangePicker1.ClientID %>"),
                    $find("<%= RadDateTimePicker1.ClientID %>"),
                    $find("<%= RadDateTimePicker2.ClientID %>"),
                    "<%= RangeSummary.ClientID %>");
            }
        </script>
    </telerik:RadCodeBlock>

    <div class="range-picker-summary" aria-live="polite">
        <span>Selected range</span>
        <asp:Label ID="RangeSummary" runat="server" />
    </div>

    <telerik:RadDateRangePicker RenderMode="Lightweight" ID="RadDateRangePicker1" runat="server"
        Width="100%" ShowPopupOnFocus="true">
        <Calendar MultiViewColumns="2" MultiViewRows="1" EnableKeyboardNavigation="true">
            <FooterTemplate>
                <div class="range-picker-popup-footer">
                    <div class="range-picker-popup-presets" aria-labelledby="presets-heading">
                        <h3 id="presets-heading">Presets</h3>
                        <div class="range-picker-preset-list">
                            <button type="button" class="range-preset" data-range="today"
                                aria-pressed="false"
                                onmousedown="return demo.keepPopupOpen(event);"
                                onclick="return demo.selectPreset(this, event);">Today</button>
                            <button type="button" class="range-preset" data-range="yesterday"
                                aria-pressed="false"
                                onmousedown="return demo.keepPopupOpen(event);"
                                onclick="return demo.selectPreset(this, event);">Yesterday</button>
                            <button type="button" class="range-preset" data-range="last7"
                                aria-pressed="false"
                                onmousedown="return demo.keepPopupOpen(event);"
                                onclick="return demo.selectPreset(this, event);">Last 7 days</button>
                            <button type="button" class="range-preset" data-range="last14"
                                aria-pressed="false"
                                onmousedown="return demo.keepPopupOpen(event);"
                                onclick="return demo.selectPreset(this, event);">Last 14 days</button>
                            <button type="button" class="range-preset" data-range="last30"
                                aria-pressed="false"
                                onmousedown="return demo.keepPopupOpen(event);"
                                onclick="return demo.selectPreset(this, event);">Last 30 days</button>
                            <button type="button" class="range-preset" data-range="thisWeek"
                                aria-pressed="false"
                                onmousedown="return demo.keepPopupOpen(event);"
                                onclick="return demo.selectPreset(this, event);">This week</button>
                            <button type="button" class="range-preset" data-range="lastWeek"
                                aria-pressed="false"
                                onmousedown="return demo.keepPopupOpen(event);"
                                onclick="return demo.selectPreset(this, event);">Last week</button>
                            <button type="button" class="range-preset" data-range="thisMonth"
                                aria-pressed="false"
                                onmousedown="return demo.keepPopupOpen(event);"
                                onclick="return demo.selectPreset(this, event);">This month</button>
                            <button type="button" class="range-preset" data-range="lastMonth"
                                aria-pressed="false"
                                onmousedown="return demo.keepPopupOpen(event);"
                                onclick="return demo.selectPreset(this, event);">Last month</button>
                            <button type="button" class="range-preset" data-range="nextMonth"
                                aria-pressed="false"
                                onmousedown="return demo.keepPopupOpen(event);"
                                onclick="return demo.selectPreset(this, event);">Next month</button>
                        </div>
                    </div>
                    <div class="range-picker-actions">
                        <button type="button" class="range-update"
                            onclick="return demo.applyRange();">Update</button>
                        <span>Apply the selected calendar range to the date-time outputs.</span>
                    </div>
                </div>
            </FooterTemplate>
        </Calendar>
        <StartDatePicker DateInput-Label="Date range start" Width="100%" />
        <EndDatePicker DateInput-Label="Date range end" Width="100%" />
        <ClientEvents OnDateSelected="demo.onRangeDateSelected" />
    </telerik:RadDateRangePicker>

    <div class="range-picker-outputs">
        <div>
            <span>Start</span>
            <telerik:RadDateTimePicker RenderMode="Lightweight" ID="RadDateTimePicker1" runat="server"
                Width="100%" ShowPopupOnFocus="true">
                <DateInput DateFormat="M/d/yyyy h:mm tt" DisplayDateFormat="M/d/yyyy h:mm tt" />
                <ClientEvents OnDateSelected="demo.onStartDateTimeSelected" />
            </telerik:RadDateTimePicker>
        </div>
        <div>
            <span>End</span>
            <telerik:RadDateTimePicker RenderMode="Lightweight" ID="RadDateTimePicker2" runat="server"
                Width="100%" ShowPopupOnFocus="true">
                <DateInput DateFormat="M/d/yyyy h:mm tt" DisplayDateFormat="M/d/yyyy h:mm tt" />
                <ClientEvents OnDateSelected="demo.onEndDateTimeSelected" />
            </telerik:RadDateTimePicker>
        </div>
    </div>
</asp:Content>
````

### 2. Set the initial range on the server

The following code initializes the range to the last seven calendar days. The end DateTimePicker receives the end of the current day, while the calendar itself works with date-only values.

````C#
using System;

public partial class CustomDateTimeRangePicker : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
        {
            DateTime startDate = DateTime.Today.AddDays(-6);
            DateTime endDate = DateTime.Today;

            RadDateRangePicker1.RangeSelectionStartDate = startDate;
            RadDateRangePicker1.RangeSelectionEndDate = endDate;
            RadDateTimePicker1.SelectedDate = startDate;
            RadDateTimePicker2.SelectedDate = endDate.AddDays(1).AddMinutes(-1);
        }
    }
}
````

### 3. Add the client-side range and preset logic

The script below keeps two states:

- The calendar selection, which is updated immediately when the user chooses a preset or selects dates manually.
- The final DateTimePicker values, which are updated only after the user selects **Update**.

The `pendingUseDayBounds` flag makes preset ranges use 12:00 AM for the start and 11:59 PM for the end. Manual calendar changes retain the time values already selected in the DateTimePicker controls.

Save the following code in the `scripts.js` file referenced by the page:

````JavaScript
(function (window) {
    var rangePicker;
    var startDateTimePicker;
    var endDateTimePicker;
    var rangeSummary;
    var pendingStartDate;
    var pendingEndDate;
    var pendingUseDayBounds;
    var suppressRangeDateSelected;

    function cloneDate(date) {
        return new Date(date.getTime());
    }

    function startOfDay(date) {
        var result = cloneDate(date);
        result.setHours(0, 0, 0, 0);
        return result;
    }

    function endOfDay(date) {
        var result = startOfDay(date);
        result.setHours(23, 59, 0, 0);
        return result;
    }

    function startOfWeek(date) {
        var result = startOfDay(date);
        result.setDate(result.getDate() - result.getDay());
        return result;
    }

    function endOfWeek(date) {
        var result = startOfWeek(date);
        result.setDate(result.getDate() + 6);
        return endOfDay(result);
    }

    function startOfMonth(date) {
        return new Date(date.getFullYear(), date.getMonth(), 1);
    }

    function endOfMonth(date) {
        return endOfDay(new Date(date.getFullYear(), date.getMonth() + 1, 0));
    }

    function dateOnly(date) {
        return startOfDay(date);
    }

    function formatDate(date) {
        return date.toLocaleString(undefined, {
            month: "short",
            day: "numeric",
            year: "numeric",
            hour: "numeric",
            minute: "2-digit"
        });
    }

    function getPresetRange(key) {
        var today = startOfDay(new Date());
        var weekStart = startOfWeek(today);

        switch (key) {
        case "today":
            return { start: today, end: endOfDay(today) };
        case "yesterday":
            var yesterday = new Date(today.getFullYear(), today.getMonth(), today.getDate() - 1);
            return { start: startOfDay(yesterday), end: endOfDay(yesterday) };
        case "last7":
            return {
                start: startOfDay(new Date(today.getFullYear(), today.getMonth(), today.getDate() - 6)),
                end: endOfDay(today)
            };
        case "last14":
            return {
                start: startOfDay(new Date(today.getFullYear(), today.getMonth(), today.getDate() - 13)),
                end: endOfDay(today)
            };
        case "last30":
            return {
                start: startOfDay(new Date(today.getFullYear(), today.getMonth(), today.getDate() - 29)),
                end: endOfDay(today)
            };
        case "thisWeek":
            return { start: weekStart, end: endOfWeek(today) };
        case "lastWeek":
            return {
                start: startOfDay(new Date(weekStart.getFullYear(), weekStart.getMonth(), weekStart.getDate() - 7)),
                end: endOfDay(new Date(weekStart.getFullYear(), weekStart.getMonth(), weekStart.getDate() - 1))
            };
        case "thisMonth":
            return {
                start: startOfMonth(today),
                end: endOfMonth(today)
            };
        case "lastMonth":
            var lastMonth = new Date(today.getFullYear(), today.getMonth() - 1, 1);
            return {
                start: startOfMonth(lastMonth),
                end: endOfMonth(lastMonth)
            };
        case "nextMonth":
            var nextMonth = new Date(today.getFullYear(), today.getMonth() + 1, 1);
            return {
                start: startOfMonth(nextMonth),
                end: endOfMonth(nextMonth)
            };
        default:
            return null;
        }
    }

    function setDateTimePickerDate(picker, date, useDayBounds, isEnd) {
        var result = dateOnly(date);
        var currentDate = picker.get_selectedDate();

        if (useDayBounds) {
            result = isEnd ? endOfDay(date) : startOfDay(date);
        } else if (currentDate) {
            result.setHours(
                currentDate.getHours(),
                currentDate.getMinutes(),
                currentDate.getSeconds(),
                currentDate.getMilliseconds());
        } else if (isEnd) {
            result = endOfDay(date);
        }

        picker.set_selectedDate(result);
    }

    function updateSummary() {
        if (!rangeSummary) {
            return;
        }

        var startDate = startDateTimePicker.get_selectedDate();
        var endDate = endDateTimePicker.get_selectedDate();

        rangeSummary.innerHTML = startDate && endDate
            ? formatDate(startDate) + " - " + formatDate(endDate)
            : "Select a start and end date";
    }

    function setRangeSelection(startDate, endDate) {
        suppressRangeDateSelected = true;
        rangePicker.set_rangeSelectionStartDate(dateOnly(startDate));
        rangePicker.set_rangeSelectionEndDate(dateOnly(endDate));
        suppressRangeDateSelected = false;
    }

    function setPendingRange(startDate, endDate, useDayBounds) {
        pendingStartDate = startDate ? cloneDate(startDate) : null;
        pendingEndDate = endDate ? cloneDate(endDate) : null;
        pendingUseDayBounds = useDayBounds;
    }

    function setPendingRangeFromPicker(useDayBounds) {
        setPendingRange(
            rangePicker.get_rangeSelectionStartDate(),
            rangePicker.get_rangeSelectionEndDate(),
            useDayBounds);
    }

    function setActivePreset(button) {
        var buttons = document.querySelectorAll(".range-preset");

        for (var i = 0; i < buttons.length; i++) {
            buttons[i].setAttribute("aria-pressed", buttons[i] === button ? "true" : "false");
        }
    }

    function reopenPopup() {
        window.setTimeout(function () {
            if (rangePicker && !rangePicker.isPopupVisible()) {
                rangePicker.showPopup();
            }
        }, 0);
    }

    window.demo = window.demo || {};

    window.demo.initialize = function (range, start, end, summaryId) {
        rangePicker = range;
        startDateTimePicker = start;
        endDateTimePicker = end;
        rangeSummary = document.getElementById(summaryId);
        pendingStartDate = null;
        pendingEndDate = null;
        pendingUseDayBounds = false;
        suppressRangeDateSelected = false;
        updateSummary();
    };

    window.demo.keepPopupOpen = function (event) {
        if (event) {
            event.preventDefault();
            event.stopPropagation();
        }

        return false;
    };

    window.demo.selectPreset = function (button, event) {
        var range = getPresetRange(button.getAttribute("data-range"));
        var popupWasVisible = rangePicker.isPopupVisible();

        if (event) {
            event.preventDefault();
            event.stopPropagation();
        }

        if (range) {
            setRangeSelection(range.start, range.end);
            setPendingRange(range.start, range.end, true);
            setActivePreset(button);

            if (popupWasVisible) {
                reopenPopup();
            }
        }

        return false;
    };

    window.demo.applyRange = function () {
        var startDate = pendingStartDate || rangePicker.get_rangeSelectionStartDate();
        var endDate = pendingEndDate || rangePicker.get_rangeSelectionEndDate();

        if (!startDate || !endDate) {
            return false;
        }

        setDateTimePickerDate(startDateTimePicker, startDate, pendingUseDayBounds, false);
        setDateTimePickerDate(endDateTimePicker, endDate, pendingUseDayBounds, true);
        updateSummary();
        rangePicker.hidePopup();

        return false;
    };

    window.demo.onRangeDateSelected = function () {
        if (suppressRangeDateSelected) {
            return;
        }

        setPendingRangeFromPicker(false);
        setActivePreset(null);
    };

    window.demo.onStartDateTimeSelected = function (sender) {
        var selectedDate = sender.get_selectedDate();

        if (selectedDate) {
            rangePicker.set_rangeSelectionStartDate(dateOnly(selectedDate));
            setPendingRangeFromPicker(false);
        }

        updateSummary();
    };

    window.demo.onEndDateTimeSelected = function (sender) {
        var selectedDate = sender.get_selectedDate();

        if (selectedDate) {
            rangePicker.set_rangeSelectionEndDate(dateOnly(selectedDate));
            setPendingRangeFromPicker(false);
        }

        updateSummary();
    };
})(window);
````

### 4. Add optional styling

The following CSS gives the calendar footer a two-column layout and makes the preset list responsive.

````CSS
.range-picker-popup-footer {
    display: grid;
    grid-template-columns: 1fr 190px;
    gap: 16px;
    padding: 12px;
    border-top: 1px solid #ddd;
    background: #fff;
    box-sizing: border-box;
}

.range-picker-preset-list {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3px;
}

.range-preset,
.range-update {
    border: 0;
    border-radius: 4px;
    padding: 7px;
    cursor: pointer;
    font: inherit;
}

.range-preset {
    background: transparent;
    text-align: left;
}

.range-preset:hover,
.range-preset:focus,
.range-preset[aria-pressed="true"] {
    background: #e6e6e6;
}

.range-update {
    width: 100%;
    background: #1976d2;
    color: #fff;
    font-weight: bold;
}

.range-picker-popup-footer span {
    display: block;
    margin-top: 8px;
    font-size: .9em;
}

@media (max-width: 760px) {
    .range-picker-popup-footer {
        grid-template-columns: 1fr;
    }
}
````

## How the solution works

The `FooterTemplate` is rendered inside the calendar popup, so the preset buttons do not need to be moved in the DOM after the popup opens. Each preset has a `data-range` attribute. The value is passed to `getPresetRange`, which returns the start and end dates for that preset.

Selecting a preset performs the following actions:

1. Updates the selected range in the calendar.
2. Stores the range in `pendingStartDate` and `pendingEndDate`.
3. Marks the selected preset with `aria-pressed="true"`.
4. Keeps the popup open.

Selecting dates manually in the calendar also updates the pending range, but it does not change the final DateTimePicker values. When the user selects **Update**, the pending dates are applied to the two DateTimePicker controls and the popup is closed.

Changes made directly in either DateTimePicker remain synchronized with the calendar. The date range uses date-only values, while the two DateTimePicker controls retain their time values unless a preset is applied. Presets use the start and end of the selected days.

## Customize the presets

To rename or remove a preset, edit the corresponding button in the `FooterTemplate`. To add a new preset, add a button with a new `data-range` key and handle the same key in `getPresetRange`.

For example, the following button can be added to the markup:

````ASP.NET
<button type="button" class="range-preset" data-range="lastQuarter"
    aria-pressed="false"
    onmousedown="return demo.keepPopupOpen(event);"
    onclick="return demo.selectPreset(this, event);">Last quarter</button>
````

Then add a matching case to the JavaScript function:

````JavaScript
case "lastQuarter":
    var quarterStartMonth = Math.floor(today.getMonth() / 3) * 3 - 3;
    var quarterStart = new Date(today.getFullYear(), quarterStartMonth, 1);
    var quarterEnd = new Date(today.getFullYear(), quarterStartMonth + 3, 0);

    return {
        start: startOfMonth(quarterStart),
        end: endOfMonth(quarterEnd)
    };
````

This keeps the preset configuration in the page markup while the date calculation remains in one client-side function.

## See Also

- [RadDateRangePicker Overview](https://docs.telerik.com/devtools/aspnet-ajax/controls/daterangepicker/overview)
- [RadCalendar FooterTemplate](https://www.telerik.com/products/aspnet-ajax/documentation/controls/calendar/templates/header-and-footer-templates)
- [RadDateTimePicker Overview](https://docs.telerik.com/devtools/aspnet-ajax/controls/datetimepicker/overview)
