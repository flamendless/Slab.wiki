##### Table of Contents
* [Overview](#Overview)
* [API](#API)
	* [BeginStat](#BeginStat)
	* [EndStat](#EndStat)
	* [EnableStats](#EnableStats)
	* [IsStatsEnabled](#IsStatsEnabled)
	* [FlushStats](#FlushStats)

## Overview
The Slab API offers functions that track the performance of desired sections of code. With these functions coupled together with the debug performance window, end-users will be able to see bottlenecks located within their code base quickly. To display the performance window, call the SlabDebug.Performance function.

[[Images/Stats/Stats_Overview.gif]]

## API
Below is a list of functions associated with the Stats API.

### BeginStat
Starts the timer for the specific stat in the given category.

|Parameter|Type|Description|
|:---:|---|---|
|Name|String|The name of the stat to capture.|
|Category|String|The category this stat belongs to.|

|Return|Description|
|---|---|
|Number|The handle identifying this stat capture.|

### EndStat
Ends the timer for the stat assigned to the given handle.

|Parameter|Type|Description|
|:---:|---|---|
|Number|The handle identifying a BeginStat call.|

### EnableStats
Sets the enabled state of the stats system. The system is disabled by default.

|Parameter|Type|Description|
|:---:|---|---|
|Enable|Boolean|The new state of the states system.|

### IsStatsEnabled
Query whether the stats system is enabled or disabled.

|Return|Description|
|---|---|
|Boolean|Returns whether the stats system is enabled or disabled.|

### FlushStats
Resets the stats system to an empty state.