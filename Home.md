**Welcome to the Cactus.net wiki!**

Writing complex [BDD (Behavior-driven development)](https://en.wikipedia.org/wiki/Behavior-driven_development) testing cases in Excel with table and formula, and then convert to Gherkin feature file, which can be used by [Cucumber](https://cucumber.io/), [Reqnroll](https://github.com/reqnroll/Reqnroll), [Specflow](https://github.com/specstoryai/specflow), etc.

# Features
## Feature <br>
* One Feature per one Excel File. The Feature name is based on Excel file name.  <br> <br> 
_Note: SpecFlowPlus use the Excel Title instead of FileName as the Feature name. No plan to support at this moment_

## Background <br>

## Scenario <br>

## Sheet <br>
* Sheet name starts with _ will be ignored
* Hidden sheet will be ignored (to be done)

## Data Tables <br>
* The cells need to be indented by one column, ie. the first cell has to be left empty. <br>
* The Data Table must have a column header row.  <br>
* Any data after one empty cell of the column header row will be totally ignored. <br>
* One empty row will conclude the data grid <br>

## Comments #  <br>

_Note: SpecFlowPlus supports inline comments after one space and starts w/ #. No plan to support at this moment_
## Tags @ <br>
Tags would be treated the same as comments when doing file comparison

## Localisation

# Known Issues
### KI-1 Decimal over double<br> 
Decimal is always been used instead of double as it seems that MiniExcel will inadvertently read formula cell results as double instead of decimal.

### KI-2 Read only first 100 columns 
Otherwise MiniExcel could hang even those are blank columns. Need set it as configuration later. 

# [Gherkin](https://cucumber.io/docs/gherkin/reference) Cross Reference
* Background
* Feature
* Tags: @
* Description
* Rule
* Scenario
* Scenario Outline
* Steps
> Given
> When
> Then
> And
> But
* Step Arguments
> Doc Strings
> Data Tables

# Command Line
# Convert Feature file to initial Excel File
# Doc
# Visual Studio Plug In 