Dieser Quellcode erzeugt ein Chart. 
Die Variablen: ** **String skg1 skg3 skg5 skg7 skg8 skg9 skg10 skg11 skg12 skg17 skg23 skgr skgr1****

werden durch eine vorher laufende **Dataflex Procedure** gefüllt.

Append sHtml '<h1>Chart prozentuale Verteilung der Konten pro KG  '

Append sHtml '     </h1><script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>'

Append sHtml '     <script type="text/javascript">'

Append sHtml '      google.charts.load("current", {packages:["corechart"]});'

Append sHtml '      google.charts.setOnLoadCallback(drawChart);'

Append sHtml '      function drawChart() {'

Append sHtml '        var data = google.visualization.arrayToDataTable(['

Append sHtml '          ["Task", "aktueller Bestand"],'

String skg1 skg3 skg5 skg7 skg8 skg9 skg10 skg11 skg12 skg17 skg23 skgr skgr1

Move (Append('["KG 0001",',ikg1)) to skg1

Move (Append(skg1,"],")) to skg1

Append sHtml  sKG1

Move (Append('["KG 0003",',ikg3)) to skg3

Move (Append(skg3,"],")) to skg3 

Append sHtml  sKG3

Move (Append('["KG 0005",',ikg5)) to skg5

Move (Append(skg5,"],")) to skg5 

Append sHtml  sKG5

Move (Append('["KG 0007",',ikg7)) to skg7

Move (Append(skg7,"],")) to skg7 

Append sHtml  sKG7

Move (Append('["KG 0008",',ikg8)) to skg8

Move (Append(skg8,"],")) to skg8 

Append sHtml  sKG8

Move (Append('["KG 0009",',ikg9)) to skg9

Move (Append(skg9,"],")) to skg9 

Append sHtml  sKG9

Move (Append('["KG 0010",',ikg10)) to skg10

Move (Append(skg10,"],")) to skg10 

Append sHtml  sKG10

Move (Append('["KG 0011",',ikg11)) to skg11

Move (Append(skg11,"],")) to skg11

Append sHtml  sKG11

Move (Append('["KG 0012",',ikg12)) to skg12

Move (Append(skg12,"],")) to skg12 

Append sHtml  sKG12

Move (Append('["KG 0017",',ikg17)) to skg17

Move (Append(skg17,"],")) to skg17 

Append sHtml  sKG17

Move (Append('["KG 0023",',ikg23)) to skg23

Move (Append(skg23,"],")) to skg23 

Append sHtml  sKG23

Move (Append('["KG 51-92",',(ikg51+ikg70+ikg71+ikg72+ikg90+ikg91+ikg92))) to skgr

Move (Append(skgr,"],")) to skgr 

Append sHtml  sKGr

Append sHtml '         ]);'

Append sHtml '        var options = {'

Append sHtml '        title: "Anzahl Konten nach KG ",'

Append sHtml '          pieHole: 0.4,'

Append sHtml '        };'

Append sHtml '        var chart = new google.visualization.PieChart(document.getElementById("donutchart"));'

Append sHtml '        chart.draw(data, options);'

Append sHtml '      }'

Append sHtml '    </script>'

Append sHtml '     <div id="donutchart" style="HEIGHT: 500px; WIDTH: 900px">&nbsp;'

Append sHtml '     </div>'



