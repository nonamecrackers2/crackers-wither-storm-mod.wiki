# This page is being updated to include new additions from the 4.1/3.4 update

As of 3.3/4.0, Cracker's Wither Storm Mod has added capabilities for users to override certain aspects of the Wither Storm via [resource packs](https://minecraft.fandom.com/wiki/Resource_pack). Things you can do include modifying **tractor beam colors**, the **sky darken effect colors**, and the **night shine color**.

## Examples

If you wish not to get into the details on how to create your own `colors.json` file and resource pack, feel free to use one of the examples below, and edit it as much as you'd like:

* [Sky Darken per Phase + Day/Night configuations](https://www.mediafire.com/file/2d4p06st7svmygs/CWSM_Config_Example_-_Phase_And_Night.zip/file)
* [Sky Darken per Phase](https://www.mediafire.com/file/1shj9o61li8pzm9/CWSM_Config_Example_-_Phase.zip/file)
* [Normal Example](https://www.mediafire.com/file/cd5ryy3lppcvf7r/CWSM_Config_Example.zip/file)
* [Normal Example + Day/Night configurations](https://www.mediafire.com/file/v9xrz9ya9ln75jx/CWSM_Config_Example_-_Night.zip/file)

## Prerequisites
* Be familiar with how to create your own [resource pack](https://minecraft.fandom.com/wiki/Resource_pack) 
* Have a basic understanding of JSON syntax/formatting

## The `colors.json` file

Begin by creating a new JSON file called `colors.json`, located in `assets/witherstormmod/config` in your resource pack. Here you can begin specifying color RGB values for the various config options. Everything is optional and not required to be present. If it's not present, it will use the default color built in the mod.

All color values are stored in a JSON object, with `red`, `green`, and `blue` integer values, ranging from `0` to `255`. Some values accept `alpha`, which also ranges from `0` to `255`. The only config that accepts this is `night_shine`.

> NOTE: Make sure to begin the file with `{` and end it with `}`, and include everything you add in between those two brackets

## Tractor Beams

`tractor_beams`: The tractor beam colors. E.x: Make the tractor beams completely red:

	"tractor_beams":
    {
	    "red": 255,
	    "green": 0,
	    "blue": 0
    }

`tractor_beams_night`: The color of the tractor beams at night. If this is not specified, the color will be the default color specified by `tractor_beams`. E.x: Make the tractor beams completely green at night:

    "tractor_beams_night":
    {
	    "red": 0,
	    "green": 255,
	    "blue": 0
    }

## Night Shine/Glare

`night_shine`: The color of the shine that glows behind the Wither Storm at night. E.x: Makes the shine completely white:

    "night_shine":
    {
	    "red": 255,
	    "green": 255,
	    "blue": 255,
	    "alpha": 75
    }

## Sky Darken Colors

The sky darken color config is a bit more advanced. It allows for certain colors during the day and night, and for each phase it is present in (5, 6, and 7). There are multiple ways you can take this:

* Specify each phase, then the colors
* Specify only the colors, which will be the same across all phases

### For each phase

Create a new JSON object called `sky_colors`. Inside `sky_colors`, create more objects, each named `5`, `6`, and `7`. These objects are for each phase they are titled (`6` is for phase 6, `7` for phase 7, etc.) Once you do this, you can populate the objects, shown below.

#### (Optional) Day/Night

Inside the phase object (e.x. `6`), you can include more objects titled `day` and `night` (you must include both, not just one). As the names suggest, colors inside these objects will be used for either day time or night time.

#### Specifying the colors

In either your phase object (e.x. `6`) or the `day`/`night` object, you can specifying objects such as `sky_darken`, `sky_darken_clouds`, and/or `sky_darken_fog`, each with a `red`, `green`, and `blue` 0-255 integer value.

* `sky_darken` modifies the color of the sky
* `sky_darken_clouds` modifies the color of the clouds
* `sky_darken_fog` modifies the color of the world fog

#### Example

	"sky_colors": {
		"5": {
			"day":
			{
				"sky_darken_fog":
				{
					"red": 255,
					"green": 69,
					"blue": 62
				}
			},
			"night":
			{
				"sky_darken_clouds":
				{
					"red": 0,
					"green": 0,
					"blue": 255
				},
				"sky_darken_fog":
				{
					"red": 133,
					"green": 69,
					"blue": 62
				}
			}
		},
		"6": {
			"sky_darken":
			{
				"red": 16,
				"green": 199,
				"blue": 56
			},
			"sky_darken_clouds":
			{
				"red": 28,
				"green": 10,
				"blue": 27
			},
			"sky_darken_fog":
			{
				"red": 107,
				"green": 222,
				"blue": 237
			}
		},
		"7": {
			"day":
			{
				"sky_darken":
				{
					"red": 96,
					"green": 0,
					"blue": 156
				},
				"sky_darken_clouds":
				{
					"red": 28,
					"green": 10,
					"blue": 27
				},
				"sky_darken_fog":
				{
					"red": 255,
					"green": 41,
					"blue": 234
				}
			},
			"night":
			{
				"sky_darken":
				{
					"red": 16,
					"green": 199,
					"blue": 56
				},
				"sky_darken_clouds":
				{
					"red": 28,
					"green": 10,
					"blue": 27
				},
				"sky_darken_fog":
				{
					"red": 107,
					"green": 222,
					"blue": 237
				}
			}
		}
	}


### For all phases

Unlike for the per-phase configuration, there is no need to create the `sky_colors` JSON object. Instead, you can create the `sky_darken`, `sky_darken_clouds`, and/or `sky_darken_fog` JSON objects directly in the base of the file. Here's an example `colors.json` file (this is the config file the mod has built-in):

	{
		"tractor_beams":
		{
			"red": 128,
			"green": 77,
			"blue": 204
		},
		"night_shine":
		{
			"red": 150,
			"green": 59,
			"blue": 255,
			"alpha": 75
		},
		"sky_darken":
		{
			"red": 20,
			"green": 0,
			"blue": 19
		},
		"sky_darken_clouds":
		{
			"red": 28,
			"green": 10,
			"blue": 27
		},
		"sky_darken_fog":
		{
			"red": 133,
			"green": 69,
			"blue": 62
		}
	}

You can specify `night` and `day` here as well. Example `colors.json` file:

	{
		"tractor_beams":
		{
			"red": 0,
			"green": 77,
			"blue": 255
		},
		"night_shine":
		{
			"red": 255,
			"green": 255,
			"blue": 255,
			"alpha": 75
		},
		"day": 
		{
			"sky_darken":
			{
				"red": 20,
				"green": 0,
				"blue": 19
			},
			"sky_darken_clouds":
			{
				"red": 28,
				"green": 10,
				"blue": 27
			},
			"sky_darken_fog":
			{
				"red": 133,
				"green": 69,
				"blue": 62
			}
		},
		"night": 
		{
			"sky_darken":
			{
				"red": 38,
				"green": 12,
				"blue": 5
			},
			"sky_darken_clouds":
			{
				"red": 93,
				"green": 10,
				"blue": 0
			},
			"sky_darken_fog":
			{
				"red": 53,
				"green": 129,
				"blue": 182
			}
		}
	}

 