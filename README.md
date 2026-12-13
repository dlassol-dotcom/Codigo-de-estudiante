        </mxCell>
        <mxCell id="attr_10" value="&lt;u&gt;id_registro&lt;/u&gt;" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontStyle=4;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1580" y="85" width="120" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_attr_10" edge="1" parent="1" source="bitacora" target="attr_10" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="attr_11" value="herramienta" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1720" y="85" width="110" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_attr_11" edge="1" parent="1" source="bitacora" target="attr_11" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="attr_12" value="prompt" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1570" y="285" width="90" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_attr_12" edge="1" parent="1" source="bitacora" target="attr_12" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="attr_13" value="que_verifico" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1670" y="285" width="120" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_attr_13" edge="1" parent="1" source="bitacora" target="attr_13" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="attr_14" value="que_cambio" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1800" y="285" width="120" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_attr_14" edge="1" parent="1" source="bitacora" target="attr_14" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="attr_15" value="&lt;u&gt;id_defensa&lt;/u&gt;" style="ellipse;whiteSpace=wrap;html=1;fillColor=#DDF3E7;strokeColor=#328653;strokeWidth=2;fontColor=#174B2C;fontStyle=4;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1580" y="650" width="115" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_attr_15" edge="1" parent="1" source="defensa" target="attr_15" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="attr_16" value="nivel" style="ellipse;whiteSpace=wrap;html=1;fillColor=#E4F3E8;strokeColor=#4F9B68;strokeWidth=1.5;fontColor=#245B36;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="1720" y="650" width="90" height="42" as="geometry"/>
        </mxCell>
        <mxCell id="link_attr_16" edge="1" parent="1" source="defensa" target="attr_16" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_est_realiza" edge="1" parent="1" source="estudiante" target="realiza" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_realiza_ent" edge="1" parent="1" source="realiza" target="entrega" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_tarea_recibe" edge="1" parent="1" source="tarea" target="recibe" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_recibe_ent" edge="1" parent="1" source="recibe" target="entrega" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_ent_tiene_bit" edge="1" parent="1" source="entrega" target="tiene_bit" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_tiene_bit_bit" edge="1" parent="1" source="tiene_bit" target="bitacora" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_ent_tiene_def" edge="1" parent="1" source="entrega" target="tiene_def" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="rel_tiene_def_def" edge="1" parent="1" source="tiene_def" target="defensa" style="edgeStyle=none;html=1;rounded=0;strokeColor=#64748B;strokeWidth=1.5;startArrow=none;endArrow=none;">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="c1" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="335" y="305" width="25" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c2" value="N" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="620" y="305" width="25" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c3" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1160" y="305" width="25" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c4" value="N" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="930" y="305" width="25" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c5" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1370" y="285" width="25" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c6" value="0..1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1550" y="285" width="55" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c7" value="1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1370" y="585" width="25" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="c8" value="0..1" style="text;html=1;strokeColor=none;fillColor=none;fontColor=#B45309;fontSize=15;fontStyle=1;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="1550" y="585" width="55" height="25" as="geometry"/>
        </mxCell>
        <mxCell id="nota" value="1:N = un estudiante puede realizar varias entregas; cada entrega corresponde a un estudiante y a una tarea. BITACORA y DEFENSA son opcionales." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#F1F5F9;strokeColor=#94A3B8;fontColor=#334155;fontSize=12;align=center;verticalAlign=middle;" vertex="1" parent="1">
          <mxGeometry x="300" y="740" width="1400" height="55" as="geometry"/>
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
