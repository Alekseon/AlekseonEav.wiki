## 1.0.2 - 1.0.3
* If Your module has his own eav structure in databse, then You need to add new table for frontend labels:

     `$eavSetup->createFrontendLabelsTable('your_attributes_table_name', 'your_attributes_frontend_labels_table_name');`


   then You need to put this name 'your_attributes_frontend_labels_table_name' into your attribute resource model:


     `protected $attributeFrontendLabelsTable = 'your_attributes_frontend_labels_table_name';`

* Change construct of Your Attribute\Grid class
Add Attribute\CollectionFactory as contruct parameter and transfer it to parent (Alekseon\AlekseonEav\Block\Adminhtml\Attribute\Grid)
You can remove method _prepareCollection() method.