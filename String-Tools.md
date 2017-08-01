# String Tools

## Plug-ins

### Format

Формирование значения строкового атрибута на основе строки формата.

Плагин позволяет установить значение строкового атрибута в соответствии со строкой формата на основе вычисляемых значений.

Настройка плагина производиться с помощью XML-строки, определяемой при регистрации плагина. XML-строка имеет следующий формат:
```
<Config>
    <Attribute>attribute_name</Attribute>
    <Format>format_string</Format>
    <Args>
        <Attribute>attribute1</Attribute>
        <Attribute>attribute2</Attribute>
        ...
        <Attribute>attributeN</Attribute>
    </Args>
</Config>
```