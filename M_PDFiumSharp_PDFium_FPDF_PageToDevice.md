# PDFium.FPDF_PageToDevice Method 
 

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static void FPDF_PageToDevice(
	FPDF_PAGE page,
	int start_x,
	int start_y,
	int size_x,
	int size_y,
	PageOrientations rotate,
	double page_x,
	double page_y,
	out int device_x,
	out int device_y
)
```


#### Parameters
&nbsp;<dl><dt>page</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_PAGE">PDFiumSharp.Types.FPDF_PAGE</a><br /></dd><dt>start_x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>start_y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>size_x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>size_y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>rotate</dt><dd>Type: <a href="T_PDFiumSharp_PageOrientations">PDFiumSharp.PageOrientations</a><br /></dd><dt>page_x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br /></dd><dt>page_y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br /></dd><dt>device_x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>device_y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd></dl>

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />[!:PdfPage.PageToDevice((int left, int top, int width, int height), double, double, PageOrientations)]<br />