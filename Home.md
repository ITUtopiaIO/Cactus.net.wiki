**Welcome to the Cactus.net wiki!**

Writing complex BDD testing cases in Excel with table and formula, and then convert to Gherkin feature file, which can be used by Cucumber, [Reqnroll](https://github.com/reqnroll/Reqnroll), Specflow, etc.

# Features
## Feature <br>
* One Feature per one Excel File. The Feature name is based on Excel file name.  <br> <br> 
_Note: SpecFlowPlus use the Excel Title instead of FileName as the Feature name. No plan to support at this moment_

## Background

## Scenario Tag

## Sheet <br>
* Sheet name starts with _ will be ignored
* Hidden sheet will be ignored (to be done)

## Data Grid <br>
* The cells need to be indented by one column, ie. the first cell has to be left empty. <br>
* The Data Grid must have a column header row.  <br>
* Any data after one empty cell of the column header row will be totally ignored. <br>
* One empty row will conclude the data grid <br>

## Comments

## Localisation

# Known Issues
### KI-1 Decimal over double<br> 
Decimal is always been used instead of double as it seems that MiniExcel will inadvertently read formula cell results as double instead of decimal.

# [Gherkin](https://cucumber.io/docs/gherkin/reference) Cross Reference
* Background
* Feature
* Tags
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