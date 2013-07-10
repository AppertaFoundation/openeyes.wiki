If data from a module needs to be exposed to other modules, then this should be done through an API abstracting. The core contains a BaseAPI model that the module API should inherit from:

`protected/components/BaseAPI.php`

The module API should be named for the module name. So a module called `OphTrEyeremoval` should have an API class of `OphTrEyeremoval_API.php` in the components directory of the module.

To retrieve an instance of a module API:

`$api = Yii::app()->moduleAPI->get('OphTrEyeremoval');`

Although exceptions might currently exist, API methods in general should be stateless, with all relevant data passed into the function.

i.e.


	public function getLetterIOPReadingBoth($patient) {
		if ($episode = $patient->getEpisodeForCurrentSubspecialty()) {
			if ($iop = $this->getElementForLatestEventInEpisode($patient, $episode, 'Element_OphCiExamination_IntraocularPressure')) {
				return $iop->getLetter_reading('right')." on the right, and ".$iop->getLetter_reading('left')." on the left";
			}
		}
	}

should be:

	public function getLetterIOPReadingBoth($patient, $episode) {
		if ($iop = $this->getElementForLatestEventInEpisode($patient, $episode, 'Element_OphCiExamination_IntraocularPressure')) {
			return $iop->getLetter_reading('right')." on the right, and ".$iop->getLetter_reading('left')." on the left";
		}
	}
