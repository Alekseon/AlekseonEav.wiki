## Creating Eav important tables

In Your setup You can use class:

`Alekseon\AlekseonEav\Setup\EavSchemaSetupFactory`


`function createEavAttributeTable(
$attributeTableName
)`


`function createEavEntitiesTables(
        $attributeTableName,
        $eavEntityTablesPrefix,
        $entitiesToCreate = null,
        $entityTableName = null,
        $entityTableIdField = 'entity_id'
    )`


`function createOptionTables(
     $attributeTableName, 
     $optionsTableName
  )`

But, You can also run all of this functions just by calling one method:

`function createFrontendLabelsTable($attributeTableName, $attributeFrontendLabelsTableName)

    public function createFullEavStructure(
        $attributeTableName,
        $eavEntityTablesPrefix,
        $entitiesToCreate = null,
        $entityTableName = null,
        $entityTableIdField = 'entity_id'
    )`