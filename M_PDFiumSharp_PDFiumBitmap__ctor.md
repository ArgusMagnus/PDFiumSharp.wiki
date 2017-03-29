# PDFiumBitmap Constructor (Int32, Int32, BitmapFormats, IntPtr, Int32)
 

Creates a new <a href="T_PDFiumSharp_PDFiumBitmap">PDFiumBitmap</a> using memory allocated by the caller. The caller is responsible for freeing the memory and that the adress stays valid during the lifetime of the returned <a href="T_PDFiumSharp_PDFiumBitmap">PDFiumBitmap</a>.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public PDFiumBitmap(
	int width,
	int height,
	BitmapFormats format,
	IntPtr scan0,
	int stride
)
```


#### Parameters
&nbsp;<dl><dt>width</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The width of the new bitmap.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The height of the new bitmap.</dd><dt>format</dt><dd>Type: <a href="T_PDFiumSharp_BitmapFormats">PDFiumSharp.BitmapFormats</a><br />The format of the new bitmap.</dd><dt>scan0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />The adress of the memory block which holds the pixel values.</dd><dt>stride</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes per image row.</dd></dl>

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFiumBitmap">PDFiumBitmap Class</a><br /><a href="Overload_PDFiumSharp_PDFiumBitmap__ctor">PDFiumBitmap Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />