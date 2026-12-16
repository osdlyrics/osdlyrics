#
# Copyright (C) 2011  Tiger Soldier
#
# This file is part of OSD Lyrics.
#
# OSD Lyrics is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
#
# OSD Lyrics is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with OSD Lyrics.  If not, see <https://www.gnu.org/licenses/>.
#

SUBDIRS = dbusext daemon players lyricsources tools

ol_PYTHON = \
	app.py \
	config.py \
	consts.py \
	pattern.py \
	lrc.py \
	utils.py \
	errors.py \
	player_proxy.py \
	timer.py \
	metadata.py \
	lyricsource.py \
	$(NULL)

nodist_ol_PYTHON = \
	__init__.py \
	$(NULL)

EXTRA_DIST = \
	__init__.py.in \
	$(NULL)

oldir = @pkgpythondir@

