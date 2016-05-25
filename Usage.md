```xml
<target name="preprocessing">
	<phppre lineSeparator="CRLF" outputMethod="REMOVE">
		<fileset dir="../project/">
			<include name="**/*.php" />
		</fileset>
	</phppre>
</target>
```

Please check [[attribute list|Attributes]] to adjust task to your needs.

> **Note:** Currently PHPPre supports only *fileset* type.