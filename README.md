<?xml version='1.0' encoding='utf-8'?>
<mxfile host="app.diagrams.net" type="device">
  <diagram id="entrega-tareas-er" name="Sistema de Entrega de Tareas">
    <mxGraphModel dx="1600" dy="1000" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1800" pageHeight="1100" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="title" value="DIAGRAMA ENTIDAD–RELACIÓN | SISTEMA DE ENTREGA DE TAREAS" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#243B53;fontSize=22;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="200" y="20" width="1400" height="50" as="geometry" />
        </mxCell>
        <mxCell id="est" value="ESTUDIANTE" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#DCEBFA;strokeColor=#3976B9;strokeWidth=2;fontColor=#17365D;fontStyle=1;fontSize=16;" vertex="1" parent="1">
          <mxGeometry x="100" y="400" width="165" height="70" as="geometry" />
        </mxCell>
        <mxCell id="ent" value="ENTREGA" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#DCEBFA;strokeColor=#3976B9;strokeWidth=2;fontColor=#17365D;fontStyle=1;fontSize=16;" vertex="1" parent="1">
          <mxGeometry x="780" y="400" width="165" height="70" as="geometry" />
        </mxCell>
        <mxCell id="tar" value="TAREA" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#DCEBFA;strokeColor=#3976B9;strokeWidth=2;fontColor=#17365D;fontStyle=1;fontSize=16;" vertex="1" parent="1">
          <mxGeometry x="1450" y="400" width="165" height="70" as="geometry" />
        </mxCell>
        <mxCell id="bit" value="BITÁCORA" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#DCEBFA;strokeColor=#3976B9;strokeWidth=2;fontColor=#17365D;fontStyle=1;fontSize=16;" vertex="1" parent="1">
          <mxGeometry x="650" y="750" width="165" height="70" as="geometry" />
        </mxCell>
        <mxCell id="def" value="DEFENSA ORAL" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#DCEBFA;strokeColor=#3976B9;strokeWidth=2;fontColor=#17365D;fontStyle=1;fontSize=16;" vertex="1" parent="1">
          <mxGeometry x="1050" y="750" width="180" height="70" as="geometry" />
        </mxCell>
        <mxCell id="r1" value="REALIZA" style="shape=rhombus;whiteSpace=wrap;html=1;fillColor=#FCE8C3;strokeColor=#D69A2D;strokeWidth=2;fontColor=#754C00;fontStyle=1;fontSize=13;" vertex="1" parent="1">
          <mxGeometry x="430" y="407" width="120" height="60" as="geometry" />
        </mxCell>
        <mxCell id="r2" value="RECIBE" style="shape=rhombus;whiteSpace=wrap;html=1;fillColor=#FCE8C3;strokeColor=#D69A2D;strokeWidth=2;fontColor=#754C00;fontStyle=1;fontSize=13;" vertex="1" parent="1">
          <mxGeometry x="1180" y="407" width="120" height="60" as="geometry" />
        </mxCell>
        <mxCell id="r3" value="TIENE" style="shape=rhombus;whiteSpace=wrap;html=1;fillColor=#FCE8C3;strokeColor=#D69A2D;strokeWidth=2;fontColor=#754C00;fontStyle=1;fontSize=13;" vertex="1" parent="1">
          <mxGeometry x="690" y="590" width="100" height="55" as="geometry" />
        </mxCell>
        <mxCell id="r4" value="TIENE" style="shape=rhombus;whiteSpace=wrap;html=1;fillColor=#FCE8C3;strokeColor=#D69A2D;strokeWidth=2;fontColor=#754C00;fontStyle=1;fontSize=13;" vertex="1" parent="1">
          <mxGeometry x="1090" y="590" width="100" height="55" as="geometry" />
        </mxCell>
        <mxCell id="e1" edge="1" parent="1" source="est" target="r1" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e2" edge="1" parent="1" source="r1" target="ent" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e3" edge="1" parent="1" source="tar" target="r2" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e4" edge="1" parent="1" source="r2" target="ent" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e5" edge="1" parent="1" source="ent" target="r3" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e6" edge="1" parent="1" source="r3" target="bit" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e7" edge="1" parent="1" source="ent" target="r4" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e8" edge="1" parent="1" source="r4" target="def" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a0" value="&lt;u&gt;codigo_estudiante: 12345&lt;/u&gt;" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontStyle=4;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="70" y="250" width="150" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae0" edge="1" parent="1" source="est" target="a0" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a1" value="paralelo: A" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="245" y="250" width="100" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae1" edge="1" parent="1" source="est" target="a1" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a2" value="&lt;u&gt;id_tarea&lt;/u&gt;" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontStyle=4;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1400" y="250" width="100" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae2" edge="1" parent="1" source="tar" target="a2" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a3" value="semana" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1510" y="250" width="90" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae3" edge="1" parent="1" source="tar" target="a3" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a4" value="nivel_aias" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1400" y="550" width="110" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae4" edge="1" parent="1" source="tar" target="a4" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a5" value="fecha_limite" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1520" y="550" width="125" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae5" edge="1" parent="1" source="tar" target="a5" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a6" value="&lt;u&gt;id_entrega&lt;/u&gt;" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontStyle=4;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="740" y="250" width="110" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae6" edge="1" parent="1" source="ent" target="a6" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a7" value="pdf" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="870" y="250" width="80" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae7" edge="1" parent="1" source="ent" target="a7" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a8" value="fecha_hora_envio" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="700" y="550" width="150" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae8" edge="1" parent="1" source="ent" target="a8" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a9" value="nota" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="870" y="550" width="85" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae9" edge="1" parent="1" source="ent" target="a9" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a10" value="&lt;u&gt;id_registro&lt;/u&gt;" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontStyle=4;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="600" y="880" width="120" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae10" edge="1" parent="1" source="bit" target="a10" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a11" value="herramienta" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="730" y="880" width="110" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae11" edge="1" parent="1" source="bit" target="a11" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a12" value="prompt" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="590" y="950" width="90" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae12" edge="1" parent="1" source="bit" target="a12" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a13" value="que_verifico" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="690" y="950" width="120" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae13" edge="1" parent="1" source="bit" target="a13" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a14" value="que_cambio" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="820" y="950" width="120" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae14" edge="1" parent="1" source="bit" target="a14" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a15" value="&lt;u&gt;id_defensa&lt;/u&gt;" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontStyle=4;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1010" y="880" width="110" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae15" edge="1" parent="1" source="def" target="a15" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a16" value="nivel" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1140" y="880" width="90" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae16" edge="1" parent="1" source="def" target="a16" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="c1" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="300" y="375" width="25" height="25" as="geometry" />
        </mxCell>
        <mxCell id="c2" value="N" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="640" y="375" width="25" height="25" as="geometry" />
        </mxCell>
        <mxCell id="c3" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1360" y="375" width="25" height="25" as="geometry" />
        </mxCell>
        <mxCell id="c4" value="N" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1000" y="375" width="25" height="25" as="geometry" />
        </mxCell>
        <mxCell id="c5" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="780" y="520" width="25" height="25" as="geometry" />
        </mxCell>
        <mxCell id="c6" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="680" y="690" width="55" height="25" as="geometry" />
        </mxCell>
        <mxCell id="c7" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="945" y="520" width="25" height="25" as="geometry" />
        </mxCell>
        <mxCell id="c8" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1190" y="690" width="55" height="25" as="geometry" />
        </mxCell>
        <mxCell id="legend" value="CARDINALIDAD: 1 = uno | N = muchos.  PARTICIPACIÓN: cada ENTREGA pertenece obligatoriamente a un ESTUDIANTE y una TAREA; cada ENTREGA tiene obligatoriamente BITÁCORA DE IA y DEFENSA ORAL.&#10;REGLA: el reenvío de una tarea se permite únicamente con justificación. BITÁCORA DE IA y DEFENSA ORAL son obligatorias." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#F1F5F9;strokeColor=#94A3B8;fontColor=#334155;fontSize=12;align=left;verticalAlign=middle;spacing=8;" vertex="1" parent="1">
          <mxGeometry x="250" y="1030" width="1300" height="55" as="geometry" />
        </mxCell>
        <mxCell id="a17" value="nombres_apellidos: Daniela Lasso" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontSize=11;" vertex="1" parent="1">
          <mxGeometry x="35" y="180" width="190" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae17" edge="1" parent="1" source="est" target="a17" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a18" value="carrera: Ingeniería en Sistemas de Información" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontSize=11;" vertex="1" parent="1">
          <mxGeometry x="35" y="315" width="220" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae18" edge="1" parent="1" source="est" target="a18" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a19" value="nivel: Tercer semestre" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontSize=11;" vertex="1" parent="1">
          <mxGeometry x="275" y="315" width="155" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae19" edge="1" parent="1" source="est" target="a19" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a20" value="justificacion_reenvio (si aplica)" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontSize=11;" vertex="1" parent="1">
          <mxGeometry x="960" y="250" width="220" height="42" as="geometry" />
        </mxCell>
        <mxCell id="ae20" edge="1" parent="1" source="ent" target="a20" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
