# PDFiumBitmap Constructor (Int32, Int32, Boolean)
 

Creates a new <a href="T_PDFiumSharp_PDFiumBitmap">PDFiumBitmap</a>. Unmanaged memory is allocated which must be freed by calling <a href="M_PDFiumSharp_PDFiumBitmap_Dispose">Dispose()</a>.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public PDFiumBitmap(
	int width,
	int height,
	bool hasAlpha
)
```


#### Parameters
&nbsp;<dl><dt>width</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The width of the new bitmap.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The height of the new bitmap.</dd><dt>hasAlpha</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A value indicating wheter the new bitmap has an alpha channel.</dd></dl>

## Remarks
A bitmap created with this overload always uses 4 bytes per pixel. Depending on *hasAlpha* the <a href="P_PDFiumSharp_PDFiumBitmap_Format">Format</a> is then either <a href="T_PDFiumSharp_BitmapFormats">FPDFBitmap_BGRA</a> or <a href="T_PDFiumSharp_BitmapFormats">FPDFBitmap_BGRx</a>.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFiumBitmap">PDFiumBitmap Class</a><br /><a href="Overload_PDFiumSharp_PDFiumBitmap__ctor">PDFiumBitmap Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />