## Definition File Contents

<table>
	<tbody>
		<tr>
			<td>
				<p>File Name</p>
			</td>
			<td>
				<p>Purpose</p>
			</td>
			<td>
				<p>Format</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>
          <a href="#run_parameters">run_parameters.json</a>
        </p>
			</td>
			<td>
				<p>Contains parameters that define key attributes of the model run and relationships to other model runs.</p>
			</td>
			<td>
				<p>JSON</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>
          <a href="#model_parameters">model_parameters.json</a>
        </p>
			</td>
			<td>
				<p>Contains global parameters for a particular model configuration that may be used by multiple modules.</p>
			</td>
			<td>
				<p>JSON</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>
          <a href="#deflators">deflators.csv</a>
        </p>
			</td>
			<td>
				<p>Defines the annual deflator values, such as the consumer price index, that are used to convert currency values between different years for currency denomination.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>
          <a href="#geo">geo.csv</a>
        </p>
			</td>
			<td>
				<p>Describes&nbsp;all of&nbsp;the geographic relationships for the model and the names of geographic entities in a CSV formatted text file.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>
          <a href="#units">units.csv</a>
        </p>
			</td>
			<td>
				<p>Describes the default units to be used for storing complex data types in the model. This file should NOT be modified by the user.</p>
			</td>
			<td>
				<p>CSV</p>
			</td>
		</tr>
	</tbody>
</table>

<a href="#top">Go To Top</a>

## Model Run Parameters

<a id="run_parameters"></a>
### `run_parameters.json`

A more detailed description of the file can be found [here](https://github.com/visioneval/VisionEval/blob/master/api/model_system_design.md#61-model-directory-structure). The results of a model run are stored in a directory with the name specified by `DatastoreName`. This name should be changed when running different scenarios. For example, when running the base scenario, the output directory name can be set to *BaseScenario* by specifying `"DatastoreName": "BaseScenario"` in the file. The format of this file is as follows:

```json

{ 

    "Model": "VERSPM Test", 

    "Scenario": "Test", 

    "Description": "Test of VERSPM", 

    "Region": "San Diego", 

    "BaseYear": "2016", 

    "Years": ["2016", "2035"], 

    "DatastoreName": "Datastore", 

    "DatastoreType": "RD", 

    "Seed": 1 

} 

```

<a href="#top">Go To Top</a>

<a id="model_parameters"></a>
### `model_parameters.json`

A more detailed description of the file and its structure can be
found [here](https://github.com/visioneval/VisionEval/blob/master/api/model_system_design.md#61-model-directory-structure). The format of this file is as follows:

```json

[ 

  {"NAME": "ValueOfTime",  

   "VALUE": "18",  

   "TYPE": "double",  

   "UNITS": "base cost year dollars per hour" 

  } 

] 

```

<a href="#top">Go To Top</a>

<a id="deflators"></a>
### `deflators.csv`

This file does not need to be modified if the input dataset uses dollar values for any of the years contained in this file. The format of the file is as follows:
<table>
	<tbody>
		<tr>
			<td>
				<p><strong>Year</strong></p>
			</td>
			<td>
				<p><strong>Value</strong></p>
			</td>
		</tr>
		<tr>
			<td>
				<p>2010</p>
			</td>
			<td>
				<p>100</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>2011</p>
			</td>
			<td>
				<p>103.033</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>2012</p>
			</td>
			<td>
				<p>104.68</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>2013</p>
			</td>
			<td>
				<p>106.051</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>2014</p>
			</td>
			<td>
				<p>108.018</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>2015</p>
			</td>
			<td>
				<p>109.766</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>2016</p>
			</td>
			<td>
				<p>111.924</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>2017</p>
			</td>
			<td>
				<p>115.297</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>2018</p>
			</td>
			<td>
				<p>119.181</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>2019</p>
			</td>
			<td>
				<p>121.987</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>2020</p>
			</td>
			<td>
				<p>123.272</p>
			</td>
		</tr>
	</tbody>
</table>

<a href="#top">Go To Top</a>

<a id="units"></a>
### `units.csv`

This file should NOT be modified by the user. The format of the file is
as follows:

<table>
	<tbody>
		<tr>
			<td>
				<p><strong>Type</strong></p>
			</td>
			<td>
				<p><strong>Units</strong></p>
			</td>
		</tr>
		<tr>
			<td>
				<p>currency</p>
			</td>
			<td>
				<p>USD</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>distance</p>
			</td>
			<td>
				<p>MI</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>area</p>
			</td>
			<td>
				<p>SQMI</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>mass</p>
			</td>
			<td>
				<p>KG</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>volume</p>
			</td>
			<td>
				<p>GAL</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>time</p>
			</td>
			<td>
				<p>DAY</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>energy</p>
			</td>
			<td>
				<p>GGE</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>people</p>
			</td>
			<td>
				<p>PRSN</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>vehicles</p>
			</td>
			<td>
				<p>VEH</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>trips</p>
			</td>
			<td>
				<p>TRIP</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>households</p>
			</td>
			<td>
				<p>HH</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>employment</p>
			</td>
			<td>
				<p>JOB</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>activity</p>
			</td>
			<td>
				<p>HHJOB</p>
			</td>
		</tr>
	</tbody>
</table>

<a href="#top">Go To Top</a>

<a id="geo"></a>
### `geo.csv`

A more detailed description of this file and its structure, as used by SDRSPM, can be found [here]()*.

<table>
	<tbody>
		<tr>
			<td>
				<p><strong>Column Name</strong></p>
			</td>
			<td>
				<p><strong>Description</strong></p>
			</td>
		</tr>
		<tr>
			<td>
				<p>Azone</p>
			</td>
			<td>
				<p>19 cities in San Diego County</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>Bzone</p>
			</td>
			<td>
				<p>SANDAG TAZ version 13</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>Czone</p>
			</td>
			<td>
				<p>Not Applicable&nbsp;(NA)</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>Marea</p>
			</td>
			<td>
				<p>the union of core Urban area and area with 2016 transit service</p>
			</td>
		</tr>
	</tbody>
</table>

[**Azone**](https://github.com/visioneval/VisionEval/blob/master/api/model_system_design.md#62-model-geography), [**Bzone**](https://github.com/visioneval/VisionEval/blob/master/api/model_system_design.md#62-model-geography),
and [**Marea**](https://github.com/visioneval/VisionEval/blob/master/api/model_system_design.md#62-model-geography) should
remain consistent with the input data. The format of the file is as
follows:

<table>
	<tbody>
		<tr>
			<td>
				<p><strong>Azone</strong></p>
			</td>
			<td>
				<p><strong>Bzone</strong></p>
			</td>
			<td>
				<p><strong>Czone</strong></p>
			</td>
			<td>
				<p><strong>Marea</strong></p>
			</td>
		</tr>
		<tr>
			<td>
				<p>12</p>
			</td>
			<td>
				<p>13</p>
			</td>
			<td>
				<p>NA</p>
			</td>
			<td>
				<p>SD-Urban-TransitService</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>19</p>
			</td>
			<td>
				<p>14</p>
			</td>
			<td>
				<p>NA</p>
			</td>
			<td>
				<p>None</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>19</p>
			</td>
			<td>
				<p>15</p>
			</td>
			<td>
				<p>NA</p>
			</td>
			<td>
				<p>SD-Urban-TransitService</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>19</p>
			</td>
			<td>
				<p>16</p>
			</td>
			<td>
				<p>NA</p>
			</td>
			<td>
				<p>SD-Urban-TransitService</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>19</p>
			</td>
			<td>
				<p>17</p>
			</td>
			<td>
				<p>NA</p>
			</td>
			<td>
				<p>None</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>19</p>
			</td>
			<td>
				<p>18</p>
			</td>
			<td>
				<p>NA</p>
			</td>
			<td>
				<p>None</p>
			</td>
		</tr>
		<tr>
			<td>
				<p>&hellip;</p>
			</td>
			<td>
				<p>&hellip;</p>
			</td>
			<td>
				<p>&hellip;</p>
			</td>
			<td>
				<p>&hellip;</p>
			</td>
		</tr>
	</tbody>
</table>

A more detailed description of this file and its structure as used by SanVE can be found [here]()*. 

<a href="#top">Go To Top</a>

[Next Section: Input Files](input-files)