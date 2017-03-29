# RenderingFlags Enumeration
 

\[Missing <summary> documentation for "T:PDFiumSharp.RenderingFlags"\]

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum RenderingFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.None">**None**</td><td>0</td><td /></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.Annotations">**Annotations**</td><td>1</td><td>Set if annotations are to be rendered.</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.LcdText">**LcdText**</td><td>2</td><td>Set if using text rendering optimized for LCD display.</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.NoNativeText">**NoNativeText**</td><td>4</td><td>Don't use the native text output available on some platforms</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.Grayscale">**Grayscale**</td><td>8</td><td>Grayscale output.</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.DebugInfo">**DebugInfo**</td><td>128</td><td>Set if you want to get some debug info.</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.DontCatch">**DontCatch**</td><td>256</td><td>Set if you don't want to catch exceptions.</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.LimitImageCache">**LimitImageCache**</td><td>512</td><td>Limit image cache size.</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.ForceHalftone">**ForceHalftone**</td><td>1024</td><td>Always use halftone for image stretching.</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.Printing">**Printing**</td><td>2048</td><td>Render for printing.</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.NoSmoothText">**NoSmoothText**</td><td>4096</td><td>Set to disable anti-aliasing on text.</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.NoSmoothImage">**NoSmoothImage**</td><td>8192</td><td>Set to disable anti-aliasing on images.</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.NoSmoothPath">**NoSmoothPath**</td><td>16384</td><td>Set to disable anti-aliasing on paths.</td></tr><tr><td /><td target="F:PDFiumSharp.RenderingFlags.ReverseByteOrder">**ReverseByteOrder**</td><td>16</td><td>Set whether to render in a reverse Byte order, this flag is only used when rendering to a bitmap.</td></tr></table>

## See Also


#### Reference
<a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />