# Results

Host System: 16GB RAM, Intel Xeon E3-1270V5
USB 2.0


## Activation Functions
<table>
<tr>
<th></th>	<th>Quadro K620</th>	<th>XEON E3</th>	<th>Movidius</th>	<th>TX1</th>	<th>TX2</th>
</tr>
<tr>
<td>CNN3NoActivation</td>	<td>428.54124	</td><td>402.37624</td><td>	710.0536	</td><td>1150.81002	</td><td>1031.2188</td>
</tr>
<tr>
<td>CNN3SigmoidActivation</td>	<td>437.89277	</td><td>428.77994</td><td>	676.88319	</td><td>1252.24547	</td><td>1103.91221</td>
</tr>
<tr>
<td>CNN3TanHActivation</td>	<td>414.58124	</td><td>427.51711</td><td>	719.39387	</td><td>1301.44835	</td><td>1123.64231</td>
</tr>
<tr>
<td>CNN3ReLuActivation</td>	<td>429.39127	</td><td>382.31783</td><td>	766.54671	</td><td>1155.58692	</td><td>1043.85611</td>
</tr>
<tr>
<td>CNN3leakyReLuActivation</td>	<td>455.74037	</td><td>371.86646</td><td>	760.95037</td><td>	1194.2816	</td><td>1095.19834</td>
</tr>
<tr>
<td>CNN3ELUActivation</td>	<td>451.91246	</td><td>433.97767</td><td>	-	</td><td>1233.37612	</td><td>1092.68292</td>
</tr>
<tr>
<td>CNN3SELUActivation</td>	<td>470.05499	</td><td>448.3149</td><td>	-	</td><td>1222.43136	</td><td>1098.58129</td>
</tr>
</table>


## Common Convolutional Functions

<table>
<tr>
<th></th>	<th>Quadro K620</th>	<th>XEON E3</th>	<th>Movidius</th>	<th>TX1</th>	<th>TX2</th>
</tr>
<tr>
<td>CNN3Stepped</td><td>	453.27766</td>	<td>392.50634</td><td>	739.06091</td><td>	1150.6797</td><td>	1047.14047</td>
</tr>
<tr>
<td>CNN3Maxpool</td><td>	776.51393</td>	<td>627.62717</td><td>	782.85566</td><td>	1653.5086</td><td>	1560.71842</td>
</tr>
<tr>
<td>CNN2FC1</td><td>	454.30453</td>	<td>365.99141</td><td>	703.70583</td><td>	1151.16577</td><td>	1045.88276</td>
</tr>
<tr>
<td>CNN2MaxpoolFC1</td><td>	743.65723</td>	<td>602.32086</td><td>	786.00921</td><td>	1736.8556</td><td>	1548.68612</td>
</tr>
<tr>
<td>CNNUndercompleteAutoencoder</td><td>	749.84423</td>	<td>705.50036</td><td>	758.12571</td><td>	1747.62686</td><td>	1614.61026</td>
</tr>
<tr>
<td>CNNOvercompleteAutoencoder</td><td>	1340.72887</td>	<td>1080.07707</td><td>	883.51291</td><td>	2519.1287</td><td>	2380.72711</td>
</tr>
</table>