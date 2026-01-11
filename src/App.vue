<template>
  <div id="app">
    <div class="board" ref="board">
      <div class="line" v-html="currentLine"></div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, onBeforeUnmount } from 'vue'

export default {
  name: 'App',
  setup() {
    const currentLine = ref('')
    const typingTimer = ref(null)
    const nextTimer = ref(null)
    const phrases = ['this is not for kids', 'if you are a kid','look away']
    let idx = 0

    function rand(min, max) { return Math.floor(Math.random() * (max - min + 1)) + min }
    function pick(arr) { return arr[Math.floor(Math.random() * arr.length)] }

    const fonts = ['Arial','Verdana','Times New Roman','Georgia','Courier New','Impact','Comic Sans MS','Trebuchet MS','Helvetica','monospace']

    function styleForChar(ch) {
      const color = `hsl(${rand(0,360)},${rand(50,90)}%,${rand(20,80)}%)`
      const bg = `hsla(${rand(0,360)},${rand(40,80)}%,${rand(10,60)}%,${(rand(10,30)/100)})`
      const size = `${rand(30,100)}px`
      const rotate = `${rand(-25,25)}deg`
      const skewX = `${rand(-15,15)}deg`
      const skewY = `${rand(-15,15)}deg`
      const weight = rand(300,900)
      const family = pick(fonts)
      const opacity = (rand(60,100)/100).toFixed(2)
      const letterSpacing = `${rand(-1,4)}px`
      const transform = `rotate(${rotate}) skew(${skewX},${skewY})`
      const textShadow = `${rand(-2,2)}px ${rand(-2,2)}px ${rand(0,6)}px rgba(0,0,0,${(rand(10,40)/100)})`
      const borderRadius = `${rand(0,24)}px`
      return `color:${color};background:${bg};padding:0 4px;border-radius:${borderRadius};font-size:${size};transform:${transform};display:inline-block;font-weight:${weight};font-family:'${family}';opacity:${opacity};letter-spacing:${letterSpacing};text-shadow:${textShadow};margin:0 2px;`
    }

    function renderPhraseParts(phrase) {
      return Array.from(phrase).map(ch => {
        if (ch === ' ') return '&nbsp;'
        const s = styleForChar(ch)
        const safe = ch === '<' ? '&lt;' : ch === '>' ? '&gt;' : ch
        return `<span style="${s}">${safe}</span>`
      })
    }

    function typePhrase(phrase) {
      let i = 0
      currentLine.value = ''
      if (typingTimer.value) clearTimeout(typingTimer.value)

      function step() {
        i++
        const parts = renderPhraseParts(phrase)
        currentLine.value = parts.slice(0, i).join('')
        if (i < parts.length) {
          const delay = rand(30, 140)
          typingTimer.value = setTimeout(step, delay)
        } else {
          // finished typing; schedule next phrase after a pause
          nextTimer.value = setTimeout(() => {
            pushNext()
          }, 900 + rand(0,600))
        }
      }

      step()
    }

    function pushNext() {
      const phrase = phrases[idx % phrases.length]
      if (window && window.gtag) {
        try { window.gtag('event','generate_phrase',{phrase}) } catch(e){}
      }
      idx++
      typePhrase(phrase)
    }

    function loadGtag() {
      const id = 'G-XXXXXXX'
      const script1 = document.createElement('script')
      script1.async = true
      script1.src = `https://www.googletagmanager.com/gtag/js?id=${id}`
      document.head.appendChild(script1)
      const script2 = document.createElement('script')
      script2.innerHTML = `\nwindow.dataLayer = window.dataLayer || [];\nfunction gtag(){dataLayer.push(arguments);}\ngtag('js', new Date());\ngtag('config', '${id}');\n`
      document.head.appendChild(script2)
    }

    onMounted(() => {
      loadGtag()
      pushNext()
    })

    onBeforeUnmount(() => {
      if (typingTimer.value) clearTimeout(typingTimer.value)
      if (nextTimer.value) clearTimeout(nextTimer.value)
    })

    return { currentLine }
  }
}
</script>

<style>
html,body,#app{height:100%;margin:0}
body{background:#0b0b0b;font-family:system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;color:#fff}
@keyframes fadeIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:none}}
</style>
