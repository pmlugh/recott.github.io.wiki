....

Sub ExtraerTodasLasImagenesPosibles()
    Dim ws As Worksheet
    Dim shp As Shape
    Dim pic As Picture
    Dim cht As ChartObject
    Dim obj As OLEObject
    Dim ruta As String
    Dim i As Integer
    
    'Definir la ruta
    ruta = ThisWorkbook.Path & "\ImagenesExtraidas\"
    
    'Crear la carpeta si no existe
    On Error Resume Next
    MkDir ruta
    On Error GoTo 0
    
    i = 1
    
    'Recorrer todas las hojas
    For Each ws In ThisWorkbook.Worksheets
        ws.Activate
        
        'Método 1: Buscar en Shapes
        For Each shp In ws.Shapes
            On Error Resume Next
            shp.CopyPicture
            If Err.Number = 0 Then
                With ws.ChartObjects.Add(0, 0, shp.Width, shp.Height)
                    .Activate
                    ActiveChart.Paste
                    .Chart.Export ruta & "analisis" & i & ".png"
                    .Delete
                End With
                i = i + 1
            End If
            On Error GoTo 0
        Next shp
        
        'Método 2: Buscar en Pictures
        For Each pic In ws.Pictures
            On Error Resume Next
            pic.CopyPicture
            If Err.Number = 0 Then
                With ws.ChartObjects.Add(0, 0, pic.Width, pic.Height)
                    .Activate
                    ActiveChart.Paste
                    .Chart.Export ruta & "analisis" & i & ".png"
                    .Delete
                End With
                i = i + 1
            End If
            On Error GoTo 0
        Next pic
        
        'Método 3: Buscar en OLEObjects
        For Each obj In ws.OLEObjects
            On Error Resume Next
            obj.Copy
            If Err.Number = 0 Then
                With ws.ChartObjects.Add(0, 0, obj.Width, obj.Height)
                    .Activate
                    ActiveChart.Paste
                    .Chart.Export ruta & "analisis" & i & ".png"
                    .Delete
                End With
                i = i + 1
            End If
            On Error GoTo 0
        Next obj
    Next ws
    
    MsgBox "Se han extraído " & (i - 1) & " imágenes a: " & ruta & vbNewLine & _
           "Si aún faltan imágenes, por favor revise la hoja activa " & _
           "para verificar el tipo de objetos que no se extrajeron."
End Sub
