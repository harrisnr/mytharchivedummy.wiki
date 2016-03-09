## Welcome to the mytharchivedummy wiki - this is just a test repsoitory with some test modules.

(Maybe this needs to be a patch file for a few modules. These are the affected parts...)

**mpegts-mythtv.c** Module from libavformat.so (linux) enables correct enumeration of all channels (audio, video, data) within a stream/file for processing by MythTV utilities; in particular for MythArchive. MythTV ffmpeg enumerates only 8 streams - frequently exceeded by some sources (eg BBC HD-TV programme material and similar) - and incorrectly reports channels whose source is greater than 7.

**mythburn.py** Script within MythArchive that assumes correct enumeration of channels within a stream, configures and manages utilities to transcode to an alternative output medium (eg writeable DVD) for archive purposes. Needs numerous corrections to remain consistent and take advantage of a fully functional _libavformat_. Also corrects multiple typos and errors.

Another script to follow - corrected to enable correct calculation of output volume size when there are many input streams - the above work in normal circumstances where there may a small number (< 6?) of streams of small or nominal size (< 2.5GB each?).

nrh


