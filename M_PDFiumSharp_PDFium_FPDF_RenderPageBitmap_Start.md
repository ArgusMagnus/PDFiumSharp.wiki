# PDFium.FPDF_RenderPageBitmap_Start Method 
 

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static RenderingStatus FPDF_RenderPageBitmap_Start(
	FPDF_BITMAP bitmap,
	FPDF_PAGE page,
	int start_x,
	int start_y,
	int size_x,
	int size_y,
	PageOrientations rotate,
	RenderingFlags flags,
	IFSDK_PAUSE pause
)
```


#### Parameters
&nbsp;<dl><dt>bitmap</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_BITMAP">PDFiumSharp.Types.FPDF_BITMAP</a><br /></dd><dt>page</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_PAGE">PDFiumSharp.Types.FPDF_PAGE</a><br /></dd><dt>start_x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>start_y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>size_x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>size_y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>rotate</dt><dd>Type: <a href="T_PDFiumSharp_PageOrientations">PDFiumSharp.PageOrientations</a><br /></dd><dt>flags</dt><dd>Type: <a href="T_PDFiumSharp_RenderingFlags">PDFiumSharp.RenderingFlags</a><br /></dd><dt>pause</dt><dd>Type: <a href="T_PDFiumSharp_Types_IFSDK_PAUSE">PDFiumSharp.Types.IFSDK_PAUSE</a><br /></dd></dl>

#### Return Value
Type: <a href="T_PDFiumSharp_RenderingStatus">RenderingStatus</a>

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />