#!/usr/bin/env zsh
# teleprompt — a terminal teleprompter.
#
#   some-command | teleprompt [options]
#   teleprompt [options] notes.md other.txt
#
# Text starts scrolling as soon as it arrives, so you can pipe in output
# that is still being generated. Markdown symbols (#, **, `, list dashes)
# are cleaned up so they read naturally; use --raw to keep them.

setopt extended_glob no_unset pipe_fail
zmodload zsh/datetime || { print -u2 "teleprompt: needs zsh/datetime"; exit 1 }

usage() {
  cat <<'EOF'
Usage: some-command | teleprompt [options]
       teleprompt [options] FILE...

Options:
  -w, --wpm N         Reading speed in words per minute (default 150)
  -s, --size N        Text size: 1 = normal, 2 = double (default 1).
                      In kitty, sizes 1-7 work.
  -e, --eye PCT       Where the current line sits, % from the top (default 35)
  -m, --margin N      Left/right margin in columns (default 4)
  -c, --countdown N   Seconds to count down before scrolling (default 3)
  -p, --paused        Start paused (press space to begin)
  -r, --raw           Don't strip markdown symbols
  -n, --no-status     Hide the status bar
  -h, --help          Show this help

Keys while running:
  space / p     pause / resume
  up / +        faster (+10 wpm)        down / -    slower (-10 wpm)
  right / j     skip ahead a line       left / k    go back a line
  ] / [         bigger / smaller text
  g             jump to the start
  q             quit

Size 2 uses double-size lines, which work in macOS Terminal, xterm and
Konsole. In iTerm2 and most other terminals, zoom with Cmd + instead.
EOF
}

# ---------- options ----------
o_help=() o_wpm=() o_size=() o_eye=() o_margin=() o_count=() o_paused=() o_raw=() o_nostatus=()
zparseopts -D -E -F -- \
  h=o_help     -help=o_help \
  w:=o_wpm     -wpm:=o_wpm \
  s:=o_size    -size:=o_size \
  e:=o_eye     -eye:=o_eye \
  m:=o_margin  -margin:=o_margin \
  c:=o_count   -countdown:=o_count \
  p=o_paused   -paused=o_paused \
  r=o_raw      -raw=o_raw \
  n=o_nostatus -no-status=o_nostatus \
  || { print -u2 "Try 'teleprompt --help'."; exit 2 }

(( ${#o_help} )) && { usage; exit 0 }

optval() { local v=${${(P)1}[-1]#=}; [[ $v == <-> ]] || { print -u2 "teleprompt: $2 needs a whole number, got '$v'"; exit 2 }; REPLY=$v }
wpm=150 size=1 eye_pct=35 margin=4 countdown=3
(( ${#o_wpm} ))    && { optval o_wpm --wpm;          wpm=$REPLY }
(( ${#o_size} ))   && { optval o_size --size;        size=$REPLY }
(( ${#o_eye} ))    && { optval o_eye --eye;          eye_pct=$REPLY }
(( ${#o_margin} )) && { optval o_margin --margin;    margin=$REPLY }
(( ${#o_count} ))  && { optval o_count --countdown;  countdown=$REPLY }
paused=$(( ${#o_paused} > 0 ))
raw=$(( ${#o_raw} > 0 ))
show_status=$(( ${#o_nostatus} == 0 ))
[[ ${1-} == -- ]] && shift

if (( $# == 0 )) && [[ -t 0 ]]; then
  print -u2 "teleprompt: pipe some text in or give a file name."
  print -u2 "Try 'teleprompt --help'."
  exit 2
fi
for f in "$@"; do [[ -r $f ]] || { print -u2 "teleprompt: can't read '$f'"; exit 1 }; done
[[ -r /dev/tty && -w /dev/tty ]] || { print -u2 "teleprompt: needs a terminal to draw on"; exit 1 }

# Big text: kitty has a real text-sizing protocol; elsewhere use DEC double-size lines.
if [[ ${TERM-} == xterm-kitty || -n ${KITTY_WINDOW_ID-} ]]; then size_mode=kitty max_size=7
else size_mode=dec max_size=2; fi
(( size < 1 )) && size=1
(( size > max_size )) && size=$max_size
(( wpm < 30 )) && wpm=30
(( eye_pct > 90 )) && eye_pct=90

# ---------- input: copy to a temp file in the background so we can read it as it grows ----------
tmp=$(mktemp "${TMPDIR:-/tmp}/teleprompt.XXXXXX") || exit 1
if (( $# )); then cat -- "$@" >"$tmp" &
else cat >"$tmp" &
fi
reader_pid=$!
exec {in}<"$tmp"
exec {tty}<>/dev/tty

saved_stty=$(stty -g <&$tty)
cleanup() {
  print -rn -u $tty $'\e[0m\e[r\e[?25h\e[?1049l'
  stty "$saved_stty" <&$tty 2>/dev/null
  kill $reader_pid 2>/dev/null
  rm -f -- "$tmp"
}
trap cleanup EXIT
trap 'exit 130' INT TERM HUP
stty -echo -icanon min 1 time 0 <&$tty
print -rn -u $tty $'\e[?1049h\e[?25l'

# ---------- text handling ----------
raw_lines=() disp=() disp_src=() pending="" input_done=0

clean() {  # strip markdown decoration -> REPLY
  local s=${1%$'\r'}
  if (( ! raw )); then
    s=${s//\*\*/}; s=${s//__/}; s=${s//\`/}
    s=${s/#[[:space:]]#[\#]##[[:space:]]##/}              # headings
    [[ $s == [[:space:]]#(-|\*|+)[[:space:]]##* ]] &&
      s="• ${s##[[:space:]]#(-|\*|+)[[:space:]]##}"       # bullets
    [[ $s == [[:space:]]#(---|\*\*\*|___)[[:space:]]# ]] && s=""   # horizontal rules
  fi
  REPLY=$s
}

wrap_into_disp() {  # $1 text, $2 source line index
  local text=$1 src=$2 cur="" word
  local w=$(( wrap_width < 10 ? 10 : wrap_width ))
  if [[ -z ${text//[[:space:]]/} ]]; then disp+=(""); disp_src+=($src); return; fi
  for word in ${=text}; do
    while (( ${#word} > w )); do
      [[ -n $cur ]] && { disp+=("$cur"); disp_src+=($src); cur="" }
      disp+=("${word[1,w]}"); disp_src+=($src); word=${word[w+1,-1]}
    done
    [[ -z $word ]] && continue
    if [[ -z $cur ]]; then cur=$word
    elif (( ${#cur} + 1 + ${#word} <= w )); then cur+=" $word"
    else disp+=("$cur"); disp_src+=($src); cur=$word
    fi
  done
  [[ -n $cur ]] && { disp+=("$cur"); disp_src+=($src) }
}

add_raw() { clean "$1"; raw_lines+=("$REPLY"); wrap_into_disp "$REPLY" ${#raw_lines} }

pull_input() {  # read any newly arrived complete lines; returns 0 if something new
  (( input_done )) && return 1
  local line was_done=0 before=${#disp}
  kill -0 $reader_pid 2>/dev/null || was_done=1
  while true; do
    line=""
    if IFS= read -r -u $in line; then add_raw "$pending$line"; pending=""
    else pending+=$line; break
    fi
  done
  if (( was_done )); then
    [[ -n $pending ]] && { add_raw "$pending"; pending="" }
    input_done=1
  fi
  (( ${#disp} > before || was_done ))
}

measure() {
  local sz; sz=$(stty size <&$tty) || sz="24 80"
  rows=${sz% *} cols=${sz#* }
  wrap_width=$(( cols / size - 2 * margin - 2 ))
}

rewrap() {  # after a resize or size change, keep our place
  local keep=0
  (( cur <= ${#disp_src} )) && keep=${disp_src[cur]}
  disp=() disp_src=()
  local i; for (( i = 1; i <= ${#raw_lines}; i++ )); do wrap_into_disp "${raw_lines[i]}" $i; done
  if (( keep )); then cur=${disp_src[(i)$keep]}; else cur=$(( ${#disp} + 1 )); fi
}

# ---------- drawing ----------
emit() {  # $1 row, $2 style, $3 text  -> appends to $out
  local row=$1 style=$2 text=$3
  case $size_mode:$size in
    *:1)   out+=$'\e['$row$';1H'"$style$text"$'\e[0m' ;;
    dec:*) out+=$'\e['$row$';1H\e#3'"$style$text"$'\e[0m'
           out+=$'\e['$(( row + 1 ))$';1H\e#4'"$style$text"$'\e[0m' ;;
    kitty:*) out+=$'\e['$row$';1H'"$style"$'\e]66;s='$size';'"$text"$'\e\\\e[0m' ;;
  esac
}

render() {
  local avail=$(( show_status ? rows - 1 : rows ))
  local slots=$(( avail / size )) eye s idx row pad marker
  (( slots < 1 )) && slots=1
  eye=$(( slots * eye_pct / 100 )); (( eye >= slots )) && eye=$(( slots - 1 ))
  printf -v pad '%*s' $margin 
  out=$'\e[?25l'
  for (( row = 1; row <= rows; row++ )); do out+=$'\e['$row$';1H\e#5\e[2K'; done
  for (( s = 0; s < slots; s++ )); do
    idx=$(( cur - eye + s ))
    (( idx < 1 || idx > ${#disp} )) && continue
    if   (( s < eye ));  then emit $(( s * size + 1 )) $'\e[90m' "$pad  ${disp[idx]}"     # already read
    elif (( s == eye )); then emit $(( s * size + 1 )) $'\e[1;97m' "$pad▸ ${disp[idx]}"  # read this
    else                      emit $(( s * size + 1 )) $'\e[37m' "$pad  ${disp[idx]}"     # coming up
    fi
  done
  if (( cur > ${#disp} )); then
    if (( input_done )); then marker="— END —"; else marker="… waiting for more text"; fi
    emit $(( eye * size + 1 )) $'\e[2;3m' "$pad  $marker"
  fi
  if (( show_status )); then
    local state="▶ playing"; (( paused )) && state="⏸ PAUSED"
    local pos=$(( cur > ${#disp} ? ${#disp} : cur ))
    local st=" $state · $wpm wpm · size $size · line $pos/${#disp}  │  space pause  ↑↓ speed  ←→ line  [ ] size  q quit "
    out+=$'\e['$rows$';1H\e[7m'"${st[1,cols]}"$'\e[0m'
  fi
  print -rn -u $tty -- "$out"
}

line_delay() {  # seconds to hold the current line
  local text=${disp[cur]-} words
  words=${#${=text}}
  if (( words == 0 )); then REPLY=$(( 30.0 / wpm ))          # blank line: short beat
  else REPLY=$(( words * 60.0 / wpm )); (( REPLY < 0.4 )) && REPLY=0.4
  fi
}

# Wait for the current line's time to pass, handling keys meanwhile.
# Returns 0 = advance, 1 = redraw without advancing, 2 = quit.
wait_line() {
  local timed=$1 deadline key seq t t0
  if (( timed )); then line_delay; deadline=$(( EPOCHREALTIME + REPLY )); fi
  while true; do
    if (( timed && ! paused )); then
      t=$(( deadline - EPOCHREALTIME ))
      (( t <= 0 )) && return 0
      (( t > 0.2 )) && t=0.2
    else t=0.2
    fi
    t0=$EPOCHREALTIME
    key=""
    if read -t $t -k 1 -u $tty key; then
      if [[ $key == $'\e' ]]; then
        seq=""; read -t 0.05 -k 2 -u $tty seq
        case $seq in
          '[A'|OA) key=+ ;; '[B'|OB) key=- ;;
          '[C'|OC) key=j ;; '[D'|OD) key=k ;;
          *) key="" ;;
        esac
      fi
      case $key in
        q|Q) return 2 ;;
        ' '|p|P) (( paused = !paused )); return 1 ;;
        +|=) (( wpm = wpm >= 600 ? 600 : wpm + 10 )); return 1 ;;
        -|_) (( wpm = wpm <= 30 ? 30 : wpm - 10 )); return 1 ;;
        j|n) (( cur <= ${#disp} )) && (( cur++ )); return 1 ;;
        k|b) (( cur > 1 )) && (( cur-- )); return 1 ;;
        g)   cur=1; return 1 ;;
        ']') (( size < max_size )) && { (( size++ )); measure; rewrap }; return 1 ;;
        '[') (( size > 1 ))        && { (( size-- )); measure; rewrap }; return 1 ;;
      esac
    fi
    (( timed && paused )) && (( deadline += EPOCHREALTIME - t0 ))
    if (( resized )); then resized=0; measure; rewrap; return 1; fi
    if pull_input && (( ! timed )); then return 1; fi
  done
}

resized=0
TRAPWINCH() { resized=1 }

# ---------- go ----------
measure
cur=1
pull_input

for (( n = countdown; n > 0; n-- )); do
  out=$'\e[H\e[2J'
  printf -v pad '%*s' $margin ''
  emit $(( rows / 2 )) $'\e[1;97m' "$pad  Starting in $n…   (q to quit)"
  print -rn -u $tty -- "$out"
  key=""; read -t 1 -k 1 -u $tty key && [[ $key == [qQ] ]] && exit 0
  pull_input
done

while true; do
  pull_input
  render
  if (( cur <= ${#disp} )); then wait_line 1; else wait_line 0; fi
  case $? in
    0) (( cur++ )) ;;
    2) break ;;
  esac
done
