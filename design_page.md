# ArtWorkFlow Design

ArtWorkFlow is a utility that manipulates two primary objects, Painting and Exhibition. The Painting object represents individual works with metadata, and the Exhibition object represents a show with associated deadlines, events, submissions, acceptances and awards.

With entered data for both Paintings and Exhibitions, some interesting and useful functionality emerges:

* Estimated completion time
* Price estimation, given a pricing model
* Scheduling of work for show submissions
* Deadline reminders
* Report showing inventory, sales, prints, consignments, show preparation
* Assorted missing or inconsistent metadata reminders
* Kanban report

All data to be stored in readable text files.

## Features

### DOM

DOM support is intended for the creation of third party scripts and reports. DOM addresses yield string outputs as the only form of marshalling, and the supported addresses are:

* dom.painting.next
* dom.exhibition.next
* dom.[\<id\>|\<eid\>].\<meta\>
* dom.[\<id\>|\<eid\>].\<date\>.[year|month|day|age]
* dom.[all|inventory|sold|gifted|abandoned|destroyed|wip].[ids|count]
* dom.config.\<name\>

### Configuration

All configuration is the Lua state in:
    ~/.config/artworkflow/config.lua

### Extensions

All extensions and overrides are Lua functions in:

    ~/.config/artworkflow/config.lua

To enable an extension, create a Lua function of the appropriate name and signature.

### API

Artworkflow supports an API in the form of Lua functions that may be used. Those include:

* apiGetVersion
* apiGet