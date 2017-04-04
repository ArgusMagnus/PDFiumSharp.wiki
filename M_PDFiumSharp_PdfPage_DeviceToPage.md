# PdfPage.DeviceToPage Method 
 

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public ValueTuple<double, double> DeviceToPage(
	ValueTuple<int, int, int, int> displayArea,
	int deviceX,
	int deviceY,
	PageOrientations orientation = PageOrientations.Normal
)
```


#### Parameters
&nbsp;<dl><dt>displayArea</dt><dd>Type: ValueTuple(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br /></dd><dt>deviceX</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>deviceY</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>orientation (Optional)</dt><dd>Type: <a href="T_PDFiumSharp_PageOrientations">PDFiumSharp.PageOrientations</a><br /></dd></dl>

#### Return Value
Type: ValueTuple(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>, <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)

## See Also


#### Reference
<a href="T_PDFiumSharp_PdfPage">PdfPage Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />