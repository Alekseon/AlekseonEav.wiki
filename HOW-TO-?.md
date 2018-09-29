## How to add region select updated on country field change ?
* country_id field is obligatory
* create attributes "region" and "region_id"
* add renderer for region field:
<pre>
protected function _getAdditionalFormElementRenderers()
{
    return [
       'region' => $this->getLayout()->createBlock(
           \Magento\Customer\Block\Adminhtml\Edit\Renderer\Region::class
       )
    ];
}
</pre>

* set no display on region_id field:
<pre>
protected function _addAdditionalFormElementData(AbstractElement $element)
{
   if ($element->getId() == 'region_id') {
       $element->setNoDisplay(true);
   }
   return $this;
}`
</pre>