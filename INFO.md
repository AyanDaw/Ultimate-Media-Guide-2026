# Ultimate Media Guide (2026)


<details>
<summary>:warning: LEGAL DISCLAIMER</summary>
This guide is intended for educational purposes only. I am not responsible for bricked devices, dead drives, thermonuclear war, or you getting fired because the alarm app failed. Please research if you have any concerns about carrying out anything mentioned here, particularly legal concerns. YOU are choosing to go ahead, and if you point the finger at me for messing up your device/data, I will laugh at you. Check your local (by)laws before starting.
</details>


## Table of Contents
 - [1. Foundational Terminology](#foundational-terminology)
 - [2. Movie RELease Formats](#movie-release-formats)

## Foundational Terminology

* (Spatial) Resolution: Reference to the dimension and number of pixels/lines in the image. N x M, where N is the horizontal number and M is the vertical number. A higher resolution means that more visual detail could be captured (higher clarity), but it isn't necessarily going to be taking that to its full advantage if the shot is out of focus, for instance. Some get confused by the terminology, due to apparent conflicts in naming. The key thing to identify is that there are two systems at play here: The 'p/i' system (TV industry, vertical pixel / horizontal line count) and the 'K' system (cinema industry, horizontal pixel count in thousands). Standard Definition (SD) signifies 480 or 576 horizontal lines of resolution, High Definition (HD) signifies 720 pixels of vertical resolution (regardless of horizontal black bars), Full High Definition (FHD) signifies 1080 pixels of vertical resolution, "4K" according to the cinema standard signifies a resolution of 4096 x 2160 (roughly 4000 horizontal), but consumer UHD is 3840x2160, slightly narrower. 2K is a huge mess: According to the cinema standard it represents 2048×1080 (slightly wider than consumer FHD), the consumer 16:9 standard is 2560×1440 or "Quad HD" which is really 2.5K (but manufacturers don't like that), and some people call FHD 1920x1080 as 2K because 2K (2000) is approximately the same horizontal count as 1920. Why do I keep saying "lines" in addition to pixels? It is for representation of the legacy CRT format, where lines of light would literally be drawn across the screen. 

![(Spatial) Resolution](/assets/resolution.png)

* Bitrate: The amount of data being parsed per unit time (usually second). This is a more reliable method of quantifying video quality compared to resolution, but there are even better ways that we will discuss later. A 1080p movie with a higher bitrate than the same movie in 4K with a lower bitrate will generally look better, up to a certain extent, but other factors like codec and parameters are confounding factors. Amount of data is measured using bits; a 'bit' is either a 1 or a 0, a kilobit is 1000 bits, a megabit is 1000 kilobits, a gigabit is 1000 megabits. For context, a Blu-ray is generally around 25mbps (megabits per second), while a DVD is around 6mbps. There is an alternative method of measurement used for file sizes in particular, where we say that 8 bits is a byte (generally) and then you have 1024 bytes is a kilobyte (KB, capital) and so on; a 100mbps internet connection is 12.5 MB/s. Technically it is a misnomer to use 'kilo' prefixes etc for 1024, so Linux uses Kibibyte (KiB), Mebibyte (MiB), and Gibibyte (GiB) for that system, you may also see it used in certain Windows applications, but the file explorer remains with the KB/MB/GB scheme. 

* Framerate (or temporal resolution): Refers to the frequency of complete images (frames) displayed on the screen per second. A standard rate for movies is 24fps, but video formats often use 23.976fps, we will discuss this later. Action movies can go beyond this (HFR format), even reaching 120fps. It is naïve to assume that a simple increase in this number is good, especially for non-action movies, as it can produce a nasty 'Soap Opera Effect'. Be sure to turn off the motion smoothing feature (inserts artificial frames) on your TV, as it can be enabled by default, in order to preserve the creator's intended temporal presentation.

* Compression artifacts: The tradeoff for reducing your file size with a lossy method of compression, the severity will vary with the aggressiveness of the compression. Artifacs include: Blockiness (macroblocking), blurring, color bleeding, distinct color banding (especially in dark scenes), ghosting, and glitches.

![Compression artifacts](/assets/compressionartifacts.png)

* Progressive/Interlaced: A progressive scan displays each film sequentially (standard today), from top to bottom. Interlaced material (indicated by 'i' instead of 'p'), often arises on earlier formats or TV to save bandwidth, and splits each frame into two fields, where field 1 contains all odd lines and field 2 contains all even lines. Field 1 & 2 belong to different times, so when viewed together will produce a combing effect (like jagged lines in moving areas), and details in the picture can flicker (interline twitter). The physical mechanics of interlacing were historically dictated by local power grids (50Hz vs 60Hz), and we will discuss this in further detail later. All modern displays are progressive, so such video is taken through a process called deinterlacing, there are different algorithms that depend on your personal preferences and how much time you wish to wait (ranging from 'Discard' up to sophisticated proprietary algorithms). A simple single field discard drops a field entirely and stretches the remianing lines, but you lose half your vertical resolution. 'Weaving' stitches fields together to maximise static reolution, though at expense of combing. Today's various algorithms use motion adpative techniques by performing pixel-level analysis, weaving static portions of the screen together for maximum sharpness, but applying 'bobbing' (rapidly interpolating and alternating single fields) on moving areas to prevent combing. Field Dominance is important info to feed your deinterlacer, whether the content is Top Field First (TFF) or Bottom Field First (BFF) - which depends on which field comes first in time, an incorrect input will result in garbage.

![Poor deinterlacing](/assets/poordeinterlacing.png "Poor deinterlacing")
_<center>Poor deinterlacing</center>_



* Remux: In this context, remuxing simply refers to the process of copying video/audio streams from one container to another, without re-encoding (no alteration to quality). Multiplexing (muxing) is the process of combining streams into one file.

* Bit depth: This is quite a technical topic, so I will just translate all of that into what you need to know. The higher your bitdepth, the more shades of RGB you could access, meaning more colors and smoother graduation between them. The most common bitdepth is 8-bit (around 17M colors), content marked as 10-bit has over 1B colors accessible, and premium mastering formats like Dolby Vision support 12-bit (68B), but this is mapped down to 10-bit for consumer TVs.

* Bits-per-pixel (bpp): Sometimes provided in statistics. How much data is allocated to each pixel in a frame? A link between resolution, framerate, and bitrate - assuming same codec and similar parameters. For a UHD video the same bitrate as a FHD video, the data is spread out across a larger grid, so the bpp will be lower. For a high frame rate video, like 48fps vs 24fps, twice the bitrate will be required to maintain the same bpp. When bpp drops below a certain codec threshold, certain artifacts will start appearing. bpp equals bitrate (bits per second) divided by [resolution x framerate].

* HC Subs: Hardcoded subs are subtitles that are intrinsically part of the video itself (not as a separate hot-swappable file).

* Aspect ratio: The proportional relation between the width and height of the frame (W:H). Full frame is 4:3 (aka 1.33:1), present in pre-90s films and old TV broadcasts. A similar ratio 'Academy' (1.37:1, roughly the 35mm film ratio) was used in films prior to the 50s. 'American Widescreen' is 1.85:1, which is standard in US movies post 4:3. 16:9 (1.78:1) is another common ratio and is the sweet spot between both, for minimal letterboxing on HDTVs. There is the modern cinematically-associated ultrawide 2.35:1 / 2.39:1 ratio popularised by Panavision. 70mm Epics from the 50s-70s feature a ratio of 2.20:1, Ultra Panavision 70 applied anamorphic squeeze on 70mm film to achieve a super-vast 2.76:1 ratio used on films like Ben-hur. IMAX 70mmm has an immersive ratio of 1.43:1. An "open matte" is when a widescreen film shot with top and bottom parts that have been cropped is 'unmatted', revealing more vertical image and preventing letterboxing on 4:3 screens. Speaking of which, what is letterboxing? A letterbox is when black bars are present at the top and bottom of the image when widescreen is shown on a taller screen. A pillarbox is when black bars are on the left and right side, for when a taller format (like 4:3) is shown on a wide screen (like a 16:9 TV). What is quite rare is a windowbox: a combination of the two. Black bars are generally removed automatically when we encode (masters don't for compatibility reasons). A "pan & scan" is when a widescreen film is re-framed to fill a 4:3 one by cropping left and right then 'panning' to the action, so one should not assume 'open-matte' on the basis of aspect ratio alone, as the same aspect ratio can be of different area. Anamorpic widescreen is a technique used to squeeze a wide image onto a narrow film frame via an anamorphic lens (around factor 2), which can then be stretched out to normal proportions during projection; this process is no longer necessary, but some still seek out such lenses as an artistic effect: Bright lights create streaks/flares, a shallower depth of field (subject pops out more), staright lines at the frame's edge bend slightly.

* SAR/DAR/PAR: DAR = SAR x PAR is the formula. Storage Aspect Ratio is the ratio of the image (by pixel count) in the actual file; a North American DVD has a resolution of 720x480, which means its SAR is 3:2. Pixel Aspect Ratio describes the shape of the pixels themselves; modern displays use square pixels (PAR 1:1), but older formats like DVD used rectangular pixels. The Display Aspect Ratio is what you see on the screen. Following the DVD example with SAR 3:2, the widescreen PAR in NA is 32:27, so (3/2)*(32/27) = DAR 16:9 (fits widescreen).

![Aspect Ratio](/assets/aspectratio.png)

![Aspect Ratio DAR](/assets/aspectratio2.png)


## Movie RELease Formats

1. Pre-Release:

    * Workprint (WP): A leaked, unfinished cut of a film. Usually rough editing, placeholder effects, and original production sound are present (if applicable); often lacking opening titles and complete color grading. Used to be generated on non-linear editing systems using telecined footage from the original film reels. It will lack final ADR (Automated Dialogue Replacement) and may have watermarks for indexing specific frames/timecodes. Sometimes, there'd be rare leaks of material that hadn't even been assembled into a coherent timeline yet, usually just raw dailies or unedited B-roll; this is known as Pre-Workprint (PWP).

    * Screener (SCR): A pre-release DVD/BD that is sent to movie reviewers and executives. It has a watermark/message overlayed that indicates the preview nature of the disc; or even unique identifying marks. Scenes are sometimes displayed in B&W (black and white). Often distributed during Award Season. Nowaday's the industry is shifting to secure streaming portals, leading to the 'WEB-SCR' format.

    * Region 5 (R5): This is an older relic (maybe 00s / early 10s period). Due to heavy bottlegging in Region 5 (Russia, Africa, parts of Asia), studios would release very crude DVDs virtually straight off of telecine for them - weeks before the official Western release. Release groups would sync the HQ R5 video with English audio from the theatre, this would be distinguished with the tag 'R5.LiNE'. Color correction would be lacking, the picture would be often be very noisy. The Warez Scene tagged these as screeners prior to the introduction of the tag by the group 'DREAMLiGHT'.

2. Theatre-Capture Formats

    * CAMRip: Usually recorded in the movie theatre itself using a camcorder or phone. You can anticipate camera shakes, background noise from the audience, and poor framing. The audio is simply captured from the camera/phone's built-in microphone. Expect the crinkling of candy wrappers along the film's slightly-delayed soundtrack XD. Might be your only option if it is a film that has only just been released. If not recorded dead-centre, you will find the picture appears angled (keystone effect), and it may be subjected to lossy cropping in order to prevent people from coming into view. Similarly to R5, if direct theatre audio is muxed in (perhaps from a jack in the theater seat), you will get 'CAM.LiNE' or an LD tag.

    * HDCAM: A theatre-capture source that has been 'touched up' a little using enhancement software (video and/or audio), may appear muddy due to this excessive DNR/sharpening, or just from a HQ camera.

    * TeleSync (TS/PDVD): It is essentially a CAMRip but with a mounted camera; on a tripod on the cinema aisle, or in the projection booth. The audio is captured directly from the sound output. Expect a steadier image and actually synchronized sound. As for PDVD (Pre-DVD), bootleggers (particularly in Asian markets) would take a TS and and press it onto a DVD with rudimentary menus, then sell on the street - the ripped result from others is PDVD.

    * Asian-Sub: Anyone who watches early CAMRips will be familiar with the Asian theatre captures, which often have hardcoded subtitles, moving watermarks, fullscreen adverts... These are releases which originate from bootleg rings sponsored by illicit online casinos (I can recall 1XBET, don't know about today).

3. Web-Based Rips:

    * WEBRip: This is ripped from a DRM streaming service (like Netflix, Prime, etc), then re-encoded - expect noticeable compression artifacts. If it is a case of a poorly-done screen recording (WEB Cap), you could see dropped-frames and washed-out colors.

    * WEB-DL (or WEB): A direct 1:1 download of the video & audio streams - usually remuxed into an MKV container.

    I am including some common network tags later on, but I will briefly say: Not all WEB-DLs are alike, you cannot expect the same consistency as Blu-Ray, in terms of bitrate. I have found that ATVP (Apple TV+) and AMZN (Amazon) are top-notch, while NF (Netflix) and DSNP (Disney+) are slightly worse.

4. Broadcast Rips:

    * TVRip: Captured from an analog capture card via coaxial cable/antenna. This is a legacy format, today is Digital TV, but you may find use for it in terms of older TV broadcasts. This includes digital source with intermediate analog conversion.

    * SATRip: A digital Rip captured from digital satellite broadcast (DVB-S), a Standard Definition picture.

    * PDTV (Pure Digital TV): A rip captured via digital methods from the original stream (not HDMI or other decoded output). Capturing the raw DVB-T or DVB-C stream directly using a PCI TV tuner card in a computer.

    * HDTV: Captured source from a HD broadcast stream, exceeds DVD quality.

    Network logos and adverts are visible (unless edited out by releaser).

5. Analog media 'rips': Captured from the analog format and converted to a digital format. The most common options by far are VHS and LaserDisc (LD) captures, might come across Betamax. To keep it simple, digital means storage of discrete 1s and 0s, while analog stores info as a continuous physical signal - these are magnetic variations on VHS tape, and microscopic pits on a LaserDisc. This has a number of implications... You won't see compression artifacts like blocking (if watching straight from source or high bitrate capture), and the playback quality is heavily dependent on the quality of the player (unlike DVD or BD), a dirty tape head in a VCR (videocassete recorder) introduces artifacts. This means that for some archivists, it really is worth getting the best player out there to achieve signal transparency. The traditional method for 'ripping' is a digital capture card behind the player, but today many use [VHS-decode](https://github.com/oyvindln/vhs-decode/) and [LD-decode](https://github.com/happycube/ld-decode) to capture the raw, unfiltered radio frequency signals straight off the tape or disc, decode to lossless FFV1, then transcode to a releasable lossy format. Generally expect a soft image with artifacts depending on the state (tracking lines, color bleeding...) and audio hiss. May be your only choice for certain old niche/obscure films or downright unpopular films that never got rescanned for a DVD/Blu-Ray release; or if the open-matte 'cut' of the film was only released on that format (not uncommon). In relation to LDs, a technology called MUSE exists, one of the oldest HD formats (1035i in the 90s!), no time to get into it here, but feel free to look up clips. D-VHS is also worth a passing remark, although it is a digital format; I believe LTT has a video on it.

6. Video CD (VCD): A primitive digital format stored on compact disc (CD), prior to adoption of DVD. This was a much bigger phenomenon in Asia than the West, due to cheap players and resilience to humidity. Used the MPEG-1 video format, MP2 audio format, and around VHS-equivalent resolution. The bitrate was just over 1 mbps, so the compression artifacts were quite abysmal, but color seperation was better compared to VHS and it was a progressive format. Feature-length films often had to be split across multiple discs. XVCD / KVCD was the community's emulation of it, and releasers would use techniques like custom quantization matricies (discussed later) to push the MPEG limits for single/dual CD-R. Ripping the retail VCDs was done with software like VCDGear to deal with .DAT files in the MPEGAV folder and produce a .mpg file. SVCD (super-VCD) used MPEG-2 with a squarish 480p/576p resolution and support for multiple tracks.

7. Digital Versatile Disc (DVD): This is essentially the most ubiquitous format out there. As the name suggests, it stores data digitally, meaning that it can be remuxed 1:1 from the disc and DVDs can be written to (burned). Usually uses the MPEG-2 format with SD resolution, although there exists MPEG-1 compatibility for the purposes of transferring Asian VCD materials. The format has programming support, meaning interactive menus for selection of audio or bonus material can (and certainly do) exist. DVD5 is a single layer disc, with up to 4.7GB capacity, while DVD9 is dual-layer with a capacity of 8.5GB. Sony released a premium lineup of DVDs called "Superbit", which sacrificed special features and nice menus in favour of superior video & audio. It can be either interlaced or progressive. Generally, the best viewing experience for DVD will be on a CRT display over a modern panel, for various reasons.

    * DVDRip: A re-encoded rip of a retail DVD, becomes progressive. These were very popular back in the day and often compressed with early MPEG-4 codecs to fit into a CD (700mb, or dual CD 1.4G).

    * DVD-Remux: A 1:1 extraction of the movie itself from the disc, but with menus, bonus features, and alternate languages stripped out, repackaged into an MKV container.

    * DVD-R (or ISO): A complete copy of the DVD structure, including the menus and extras. This will either be distributed as an ISO image (like a DVD clone file), or a VIDEO_TS folder, which contains .VOB .BUP .IFO files. Same name even for DVD+R, which is a format that came out a few years after -R with things like better tracking and error-correction system.

    * Telecine (TC): Essentially a film print capture from the analog reel to a digital format. The quality often comparable to that of a DVD (as it follows the same process to digitize film to DVD), but there are often frame instability and color issues.

    A few movies were released on HD-DVD as their last format, so I'll briefly cover it too. HD-DVD (HD is for HighDensity) was Toshiba's failed competitor to Blu-ray. One major reason was the lower capacity (30gb dual-layer) comapred to Blu-ray. The Xbox 360 notably had a official HD-DVD addon. Despite the failure, it was superior in some ways in terms of programming, as it used Microsoft's lightweight and easy HDi format instead of the bulky BD-J. Like DVDs and BDs, these can be remuxed 1:1, extracted from the HVDVD_TS folder, wherein the .EVO files are the video.

8. Blu-Ray Disc (BD): The most popular HD/UHD home media format. It can likewise be remuxed and burned, although there are notable variations in terms of design between ordinary BD and UHD-BD, which are elaborated on in the disc authoring section. A Blu-Ray rip of the same bitrate as the respective DVD rip will almost always look nicer due to superior source material for the encoder to work with; the most common caveat is when the colors are effed with in the BD, then people end up transferring the DVD colors onto the BD video, but that's a whole seperate discussion! You get an enormous range of sizes with BD, from m-720p (~2GB) all the way up to 4K remux (can exceed 100GB). BD supports AVC, VC1, and even MPEG-2 formats - UHD-BD supports HEVC; these will all be elaborated on in due course. Set ranges from 480i (yes, interlaced) to 2160p are supported. The Blu-ray standard introduced BD-J (Java) as a programming option, which lead to many cool features being introduced, although this is now [trending downwards](/extra/trendingdownwards.md). BD comes as single-layer of 25 GB or dual-layer of 25GB each (50GB), while UHD comes as dual-layer of 25GB (BD-50), dual-layer of 33GB (BD-66), and triple-layer of 33GB (BD-100).

    * BDRip: A re-encoded rip from a retail Blu-Ray disc.

    * BRRip: A re-encoded BDRip. Rare these days, but were historically used for the CD sizes with a codec like XViD, similar to DVDRip.

    * BDRemux: No compression from the BD in terms of video or audio, 1:1. No menus.

    * (COMPLETE.)BLURAY: A complete copy of the structure, including menus and extras. Can also be an ISO image, or a BDMV folder, the videos are kept as M2TS files.

    * BD5/BD9: Referring to Blu-ray structures stored on a DVD disc, DVD-5 and DVD-9 respectively. Allowing for superior AVC compression whilst utilising low cost legacy media.

    Web is generally not up to the same standard compared to Blu-ray, with even ordinary Blu-ray often beating out 4K streams; although certainly there are even modern low-bitrate MPEG-2 BDs today that aren't up to par. With two notable exceptions: Sony Bravia Core (tagged BCORE) & Kaleidescape. BCORE can push up to 80mbps on certain titles, compared to the max of 40mbps on Blu-ray and ordinary 4K web sometimes at 15mbps lows. It can even be indistinguishable compared to certain UHD-BDs. Kaleidescape is based on the idea that you download from a catalog, then watch; the movies provided can have their own superior encodes compared to UHD-BD, from the studio masters themselves - though I am not aware of any Kaleidescape rips.
---

**Credits:** [u/TheQuranicMumin](https://www.reddit.com/user/TheQuranicMumin/)