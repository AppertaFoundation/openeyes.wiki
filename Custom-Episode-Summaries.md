(work in progress)

Custom episode summaries allow a configurable set of items to be displayed on the episode summary page on a per-subspecialty basis.


Episode summary items
=====================

Episode summary items are provided by modules.  An item consists of an entry in the `episode_summary_item` table and a widget class.

`episode_summary_item` contains an `event_type_id` referencing the event type that generates the summary item, and a human-readable name.

The item name is used to generate a widget class name by stripping whitespace and prepending with `<event_type>_Episode_`.  For example, the item named 'Medical Retinal History' provided by `OphCiExamination` is implemented as a widget named `OphCiExamination_Episode_MedicalRetinalHistory`.

The widget class should be placed in the module's `widgets/` directory and should extend the base EpisodeSummaryWidget class.  The base class provides two member variables, `episode` and `event_type`, which will be populated with the episode being displayed and your `EventType` respectively.

Apart from the above the summary item is a standard widget.  It can render view files in `widgets/views/` as normal.

For examples, see OphCiExamination which provides various items of varying complexity.


Admin tool
==========

The admin tool allows assigning available episode summary items to the default summary or a subspecialty-specific one.  The configuration is stored in the `episode_summary` table.


Episode summary rendering
=========================

The episode summary view selects the summary items for the episode's subspecialty (or the default), then loads and renders each widget in turn.
