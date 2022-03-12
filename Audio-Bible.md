# Index
* [Introduction](https://github.com/Dani-24/RPG/wiki/Audio-Bible#introduction)
* [Audio Files](https://github.com/Dani-24/RPG/wiki/Audio-Bible#audio-files)
* [Audio Integration](https://github.com/Dani-24/RPG/wiki/Audio-Bible#audio-integration)
* [Used Software](https://github.com/Dani-24/RPG/wiki/Audio-Bible#used-software)
* [Links and references](https://github.com/Dani-24/RPG/wiki/Audio-Bible#links-and-references)

# Introduction

This is the Audio Bible for our RPG project, here you can find the objectives of our project music, all the soundtrack, the Cpp code integration and which softwares have we used.

## Audio Pillars & Characteristics [*POR ACABAR / COMPLETAR*]

As our game is based on classic 2D pixel art rpg-games, the soundtrack should have that retro-looking theme, 8-bit/ 16-bit style. Some active and hight music for battles and a more relaxing and misterious theme for the overworld (Non-battle).
Some songs must be more situational, as the shop theme, if and enemy detects you before starting a battle, boss themes and chill levels theme.

## Open Source Audio

As we are doing our best effort in making an original game, we will try to make original sounds and music for this project, but as we are not musicians and to save time for priority tasks we will also use free to use sounds and music without copyright. Some of these audios comes from websites as [FreeSound](https://freesound.org), [OpenSoundMusic](https://www.opensoundmusic.com/en/home-page-2/), [Youtube](https://www.youtube.com) and [SoundCloud](https://soundcloud.com).

# Audio Files

The following tables are all the soundtrack and effects used in this project:

## Music

The following list shows all the audio files used in this project:

| Name | Audio File | Description |
| :--------: | :--------: | :---------: |
| _**GUI Themes**_ |
| Title | [music_title](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_title.ogg?raw=true) | This will be the game main theme |
| Settings | [music_settings](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_settings.ogg?raw=true) | Settings menu background music |
| Credits | [music_credits](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_credits.ogg?raw=true) | This theme will be displayed on credits |
| _**Scene Themes**_ |
| Tutorial | [music_tutorial](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_tutorial.ogg?raw=true) | Music for the tutorial BG |
| Floors Low | [music_floors_low](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_floors_low.ogg?raw=true) | Background music for the lower tower floors |
| Floors Mid | [music_floors_mid](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_floors_mid.ogg?raw=true) | Background music for the middle tower floors |
| Floors Top | [music_floors_top](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_floors_top.ogg?raw=true) | Background music for the upper tower floors |
| Floors Checkpoint | [music_floors_checkpoint](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_floors_checkpoint.ogg?raw=true) |Background music for the chill / shop / checkpoints tower floors  |
| _**Battle Themes**_ |
| Battle | [music_battle](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_battle.ogg?raw=true) | Default battle theme |
| Tutorial Battle | [music_battle_tutorial](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_battle_tutorial.ogg?raw=true) | Tutorial battle music |
| Battle Boss | [music_battle_boss](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_battle_boss.ogg?raw=true) | Default battle theme for bosses |
| _**Additional themes**_ |
| Game Over | [music_game_over](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/music/music_game_over.ogg?raw=true) | Theme that will be displayed in case that you die |

## Sound Effects

Sound effects used in this project:

| Name | Audio File | Description |
| :--------: | :--------: | :---------: |
| _**GUI Sfx**_ |
| Back | [fx_select_back](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_select_back.wav?raw=true) | HUD buttons sfx |
| Confirm | [fx_select_confirm](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_select_back.wav?raw=true) | HUD buttons sfx |
| Next | [fx_select_next](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_select_next.wav?raw=true) | HUD buttons sfx |
| _**Scene Sfx**_ |
| Activate | [fx_scene_activate](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_scene_activate.wav?raw=true) | Sfx for scene puzzles |
| Door | [fx_scene_door](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_scene_door.wav?raw=true) | Sfx for doors |
| _**Save / Load Sfx**_ |
| Load | [fx_load](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_load.wav?raw=true) | Loading Game Sfx |
| Save | [fx_save](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_save.wav?raw=true) | Saving Game Sfx |
| _**Items Sfx**_ |
| Use | [fx_items_use](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_items_use.wav?raw=true) | Use an item Sfx |
| Heal | [fx_items_heal](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_items_heal.wav?raw=true) | Heal a character Sfx |
| Key | [fx_items_key](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_items_key.wav?raw=true) | Get / Use a key Sfx |
| _**Character Sfx**_ |
| Phone | [fx_character_phone](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_character_phone.wav?raw=true) | Character Phone sfx |
| Die | [fx_character_die](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_character_die.wav?raw=true) | Sfx for party member death |
| _**Attack Sfx**_ |
| Hit | [fx_attack_hit](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_attack_hit.wav?raw=true) | Hit Sfx |
| Hit 2 | [fx_attack_hit_2](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_attack_hit_2.wav?raw=true) | Hit Sfx variation |
| Hit 3 | [fx_attack_hit_3](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_attack_hit_3.wav?raw=true) | Hit Sfx variation |
| Explosion | [fx_attack_explosion](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_attack_explosion.wav?raw=true) | Explosion sfx |
| Explosion 2 | [fx_attack_explosion_2](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_attack_explosion_2.wav?raw=true) | Explosion sfx variation |
| Fire | [fx_attack_fire](https://github.com/Dani-24/Project-RPG/blob/main/RPG-Code/Output/Assets/audio/sfx/fx_attack_fire.wav?raw=true) | Fire attack sfx |

# Audio Integration 

In this last part, we will show you the audio integration in our project, which type of audio files are we using and as we are using SDL, we will need to implement a library to put all music and sound effects in our project; luckily, there is an open source free library called [SDL_Mixer](https://www.libsdl.org/projects/SDL_mixer/) that will simplify our work.

## Audio file type

### .Ogg

Ogg files will be used for music just for one reason, .ogg files have the same quality as .mp3 files and they occupies less memory, which is a plus for us as we need to optimize our project.

### .Wav

As sound effects are not as long and big as music files are, we will use .Wav files for them, to grant them the best sound quality.

The reason for not using .wav files on music is because .wav is not compressed audio and it becomes heavy in long audios.

## SDL_Mixer

SDL_Mixer, as already mentioned, is a simple sound mixing library for SDL. It allows us to load audio files, fading between songs, basic controls as pause or volume and also to play them in different channels (allowing multiple audio files playing at the same time).

### Audio.cpp

Audio.cpp is the code file we will use to load and play audio using SDL_Mixer:

```cpp
#include "App.h"
#include "Audio.h"

#include "Defs.h"
#include "Log.h"

#include "SDL/include/SDL.h"
#include "SDL_mixer/include/SDL_mixer.h"

Audio::Audio(App* application, bool start_enabled) : Module(application, start_enabled)
{
	music = NULL;
	name.Create("audio");
}

// Destructor
Audio::~Audio()
{}

// Called before render is available
bool Audio::Awake(pugi::xml_node& config)
{
	LOG("Loading Audio Mixer");
	bool ret = true;
	SDL_Init(0);

	if (SDL_InitSubSystem(SDL_INIT_AUDIO) < 0)
	{
		LOG("SDL_INIT_AUDIO could not initialize! SDL_Error: %s\n", SDL_GetError());
		active = false;
		ret = true;
	}

	int flags = MIX_INIT_OGG;
	int init = Mix_Init(flags);

	if ((init & flags) != flags)
	{
		LOG("Could not initialize Mixer lib. Mix_Init: %s", Mix_GetError());
		active = false;
		ret = true;
	}

	// Initialize SDL_mixer
	if (Mix_OpenAudio(MIX_DEFAULT_FREQUENCY, MIX_DEFAULT_FORMAT, 2, 2048) < 0)
	{
		LOG("SDL_mixer could not initialize! SDL_mixer Error: %s\n", Mix_GetError());
		active = false;
		ret = true;
	}

	return ret;
}

// Called before quitting
bool Audio::CleanUp()
{
	if (!active)
		return true;

	LOG("Freeing sound FX, closing Mixer and Audio subsystem");

	if (music != NULL)
	{
		Mix_FreeMusic(music);
	}

	ListItem<Mix_Chunk*>* item;
	for (item = fx.start; item != NULL; item = item->next)
		Mix_FreeChunk(item->data);

	fx.clear();

	Mix_CloseAudio();
	Mix_Quit();
	SDL_QuitSubSystem(SDL_INIT_AUDIO);

	return true;
}

// Play a music file
bool Audio::PlayMusic(const char* path, float fade_time)
{
	bool ret = true;

	if (!active)
		return false;

	if (music != NULL)
	{
		if (fade_time > 0.0f)
		{
			Mix_FadeOutMusic(int(fade_time * 50.0f));
		}
		else
		{
			Mix_HaltMusic();
		}

		// this call blocks until fade out is done
		Mix_FreeMusic(music);
	}

	music = Mix_LoadMUS(path);

	if (music == NULL)
	{
		LOG("Cannot load music %s. Mix_GetError(): %s\n", path, Mix_GetError());
		ret = false;
	}
	else
	{
		if (fade_time > 0.0f)
		{
			if (Mix_FadeInMusic(music, -1, (int)(fade_time * 50.0f)) < 0)
			{
				LOG("Cannot fade in music %s. Mix_GetError(): %s", path, Mix_GetError());
				ret = false;
			}
		}
		else
		{
			if (Mix_PlayMusic(music, -1) < 0)
			{
				LOG("Cannot play in music %s. Mix_GetError(): %s", path, Mix_GetError());
				ret = false;
			}
		}
	}

	LOG("Successfully playing %s", path);
	return ret;
}

// Load WAV
unsigned int Audio::LoadFx(const char* path)
{
	unsigned int ret = 0;

	if (!active)
		return 0;

	Mix_Chunk* chunk = Mix_LoadWAV(path);

	if (chunk == NULL)
	{
		LOG("Cannot load wav %s. Mix_GetError(): %s", path, Mix_GetError());
	}
	else
	{
		fx.add(chunk);
		ret = fx.count();
	}

	return ret;
}

// Play WAV
bool Audio::PlayFx(unsigned int id, int repeat)
{
	bool ret = false;

	if (!active)
		return false;

	if (id > 0 && id <= fx.count())
	{
		Mix_PlayChannel(-1, fx[id - 1], repeat);
	}

	return ret;
}

// Change Music volume
void Audio::ChangeVolume(int volume) {
	Mix_VolumeMusic(volume);
}

// Change Sound Effects volume
void Audio::ChangeFXVolume(int volume) {
	Mix_Volume(-1, volume);
}
```
### Audio.h

Header file for Audio.cpp

```cpp
#ifndef __AUDIO_H__
#define __AUDIO_H__

#include "Module.h"

#define DEFAULT_MUSIC_FADE_TIME 2.0f

struct _Mix_Music;
struct Mix_Chunk;

class Audio : public Module
{
public:

	Audio(App* application, bool start_enabled = true);
	virtual ~Audio();

	bool Awake(pugi::xml_node&);

	bool CleanUp();

	// Play a music file
	bool PlayMusic(const char* path, float fadeTime = DEFAULT_MUSIC_FADE_TIME);

	// Load a WAV in memory
	unsigned int LoadFx(const char* path);

	// Play a previously loaded WAV
	bool PlayFx(unsigned int fx, int repeat = 0);

	// Change music volume (from 0 to 128)
	void ChangeVolume(int volume = 128);

	// Change sfx volume (from 0 to 128)
	void ChangeFXVolume(int volume = 128);

private:

	_Mix_Music* music;
	List<Mix_Chunk*>	fx;
};

#endif // __AUDIO_H__
```

# Used Software

| Icon | Software | Version | Description | Why we are using this software |
| :--------: | :--------: | :---------: | :---------: | :---------: |
| ![audacityIcon](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Audacity_Logo_nofilter.svg/2048px-Audacity_Logo_nofilter.svg.png) | [Audacity](https://audacity.es) | v3.1.3 | Audacity is a free open source software for audio editing and recording. It allows everybody to edit, fade, cut, filter and more audio options. | The main use in our project for Audacity is to cut audio files, change the volume to certain sounds and also to convert files into .ogg or .wav if it's needed. |
| ![jsfxr](https://sfxr.me/logo.svg) | [jsfxr](https://sfxr.me) | Online software | Jsfxr is a free online 8-bit sound maker which allows you to create sound effects for your game. You can create sounds mixing tons of options or you can just random pick some premade sound generators. | As the 8-bit sound fits with our game idea, we will use jsfxr for a lot of sounds as movement, attacks and items. |
| ![boscaIcon](https://i.ytimg.com/vi/fZeZ75gM9p4/maxresdefault.jpg) | [Bosca Ceoil](https://boscaceoil.net) | v2.0 | Bosca Ceoil is a super simple tool for creating music. Is free to use and targeted to indie games developers and beginners in music creation. | As we are the main targets of this program it that why we are going to use it. It allows us to make simple songs with a lot of retro-looking intrument sounds. |
| ![flStudioIcon](https://static.wikia.nocookie.net/logopedia/images/3/35/FL_Studio_20_Icon.png/revision/latest?cb=20181204192927) | [Fl Studio](https://www.image-line.com/fl-studio/) | v20.7.2 | FL Studio is a profeshional tool to compound music, as it allows musicians to connect their electrical instruments directly to the program. This is a paid software but it has a free trial version. | This program is the profesional version of Bosca Ceoil, as we are not profeshional musicians we will use this program just for some simple cool tunes. |

# Links and references

[xDeviruchi - RPG Music Pack](https://xdeviruchi.itch.io/8-bit-fantasy-adventure-music-pack)
[Jakim - Valium Candies](https://www.youtube.com/watch?v=7OhJdz2lKUE)
[DSI shop theme remastered](https://www.youtube.com/watch?v=VsGQ-O9lEcA)