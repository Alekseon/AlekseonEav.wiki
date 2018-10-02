## Creating Eav important tables

In Your setup You can use class:
<pre>
Alekseon\AlekseonEav\Setup\EavSchemaSetupFactory`
</pre>

<pre>
function createEavAttributeTable(
   $attributeTableName
)
</pre>

<pre>
function createEavEntitiesTables(
        $attributeTableName,
        $eavEntityTablesPrefix,
        $entitiesToCreate = null,
        $entityTableName = null,
        $entityTableIdField = 'entity_id'
    )
</pre>

<pre>
function createOptionTables(
     $attributeTableName, 
     $optionsTableName
  )
</pre>

<pre>
function createFrontendLabelsTable(
   $attributeTableName, 
   $attributeFrontendLabelsTableName
)
</pre>

But..., You can also run all of this functions just by calling one method:

<pre>
    public function createFullEavStructure(
        $attributeTableName,
        $eavEntityTablesPrefix,
        $entitiesToCreate = null,
        $entityTableName = null,
        $entityTableIdField = 'entity_id'
    )
</pre>