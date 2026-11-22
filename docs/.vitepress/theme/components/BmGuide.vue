<script setup>
import { computed } from "vue";
import { useData } from "vitepress";
import BmNav from "./BmNav.vue";

const { frontmatter, localeIndex } = useData();
const isEn = computed(() => localeIndex.value !== "root");
const guides = computed(() => frontmatter.value.guides ?? []);

const t = computed(() =>
  isEn.value
    ? {
        kicker: "BedrockMap tutorial",
        title: "Tutorials",
        read: "Read tutorial",
        count: `${guides.value.length} guides`,
        cta: "Download",
        lang: "中文",
        langHref: "/bm/guide/",
        back: "← Back to BedrockMap",
      }
    : {
        kicker: "BedrockMap 教程",
        title: "使用教程",
        read: "阅读教程",
        count: `${guides.value.length} 篇教程`,
        cta: "下载",
        lang: "English",
        langHref: "/en/bm/guide/",
        back: "← 返回 BedrockMap",
      },
);

const home = computed(() => (isEn.value ? "/en/bm/" : "/bm/"));
const navLinks = computed(() =>
  isEn.value
    ? [
        { text: "Home", href: "/en/bm/" },
        { text: "Platforms", href: "/en/bm/#platforms" },
        { text: "Tutorials", href: "/en/bm/guide/" },
        { text: "Shortcuts", href: "/en/bm/#shortcuts" },
        {
          text: "Source",
          href: "https://github.com/bedrock-dev/BedrockMap",
          external: true,
        },
      ]
    : [
        { text: "主页", href: "/bm/" },
        { text: "平台", href: "/bm/#platforms" },
        { text: "教程", href: "/bm/guide/" },
        { text: "快捷键", href: "/bm/#shortcuts" },
        {
          text: "源码",
          href: "https://github.com/bedrock-dev/BedrockMap",
          external: true,
        },
      ],
);
</script>

<template>
  <div class="bm">
    <BmNav
      :links="navLinks"
      :cta="t.cta"
      :lang-link="{ text: t.lang, href: t.langHref }"
      :home="home"
    />

    <main>
      <section class="bm-guide-hero">
        <div>
          <p class="bm-kicker">{{ t.kicker }}</p>
          <h1>{{ frontmatter.title ?? t.title }}</h1>
        </div>
        <div class="bm-guide-intro">
          <p>{{ frontmatter.intro }}</p>
          <span class="bm-guide-count">{{ t.count }}</span>
        </div>
      </section>

      <section class="bm-guide-index">
        <div class="bm-guide-grid">
          <a
            v-for="(g, i) in guides"
            :key="g.link"
            class="bm-guide-card"
            :href="g.link"
          >
            <span class="bm-index-num">{{ String(i + 1).padStart(2, "0") }}</span>
            <h2>{{ g.title }}</h2>
            <p>{{ g.details }}</p>
            <span class="bm-index-more">{{ t.read }} <i aria-hidden="true">↗</i></span>
          </a>
        </div>
      </section>
    </main>

    <footer class="bm-guide-footer">
      <a :href="home">{{ t.back }}</a>
      <span>BEDROCKMAP / DOCUMENTATION</span>
    </footer>
  </div>
</template>

<style scoped>
.bm-guide-hero {
  display: grid;
  grid-template-columns: minmax(0, 1.05fr) minmax(320px, 0.95fr);
  gap: 72px;
  align-items: end;
  max-width: var(--bm-max);
  margin: 0 auto;
  padding: 68px 24px 46px;
  border-bottom: 1px solid var(--bm-line);
}

.bm-guide-hero h1 {
  margin: 16px 0 0;
  font-size: clamp(46px, 7vw, 78px);
  font-weight: 730;
  line-height: 0.95;
  letter-spacing: -0.065em;
  color: var(--vp-c-text-1);
}

.bm-guide-intro p {
  max-width: 560px;
  margin: 0;
  font-size: clamp(16px, 1.8vw, 19px);
  line-height: 1.58;
  color: var(--vp-c-text-2);
}

.bm-guide-count {
  display: inline-block;
  margin-top: 13px;
  font-family: var(--vp-font-family-mono);
  font-size: 10px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--vp-c-text-3);
}

.bm-guide-index {
  max-width: var(--bm-max);
  margin: 0 auto;
  padding: 34px 24px 78px;
}

.bm-guide-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  border-top: 1px solid var(--bm-line-strong);
  border-left: 1px solid var(--bm-line);
}

.bm-guide-card {
  position: relative;
  display: flex;
  min-height: 218px;
  flex-direction: column;
  padding: 22px 22px 20px;
  border-right: 1px solid var(--bm-line);
  border-bottom: 1px solid var(--bm-line);
  color: var(--vp-c-text-1);
  text-decoration: none;
  background: color-mix(in srgb, var(--vp-c-bg-soft) 54%, transparent);
  transition:
    color 0.18s ease,
    background 0.18s ease;
}

.bm-guide-card::before {
  position: absolute;
  top: -1px;
  right: -1px;
  left: -1px;
  height: 2px;
  background: var(--bm-accent-1);
  content: "";
  opacity: 0;
  transform: scaleX(0.2);
  transform-origin: left;
  transition:
    opacity 0.2s ease,
    transform 0.2s ease;
}

.bm-guide-card:hover {
  color: var(--bm-accent-1);
  background: color-mix(in srgb, var(--bm-accent-1) 5%, var(--vp-c-bg));
}

.bm-guide-card:hover::before {
  opacity: 1;
  transform: scaleX(1);
}

.bm-index-num {
  font-family: var(--vp-font-family-mono);
  font-size: 11px;
  letter-spacing: 0.08em;
  color: var(--bm-accent-1);
}

.bm-guide-card h2 {
  max-width: 340px;
  margin: 28px 0 8px;
  font-size: clamp(19px, 2.2vw, 25px);
  font-weight: 650;
  line-height: 1.25;
  letter-spacing: -0.035em;
  color: var(--vp-c-text-1);
}

.bm-guide-card p {
  max-width: 360px;
  margin: 0 0 18px;
  font-size: 13.5px;
  line-height: 1.62;
  color: var(--vp-c-text-2);
}

.bm-index-more {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: auto;
  font-family: var(--vp-font-family-mono);
  font-size: 9.5px;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--vp-c-text-3);
}

.bm-index-more i {
  display: inline-block;
  font-style: normal;
  transition: transform 0.2s ease;
}

.bm-guide-card:hover .bm-index-more {
  color: var(--bm-accent-1);
}

.bm-guide-card:hover .bm-index-more i {
  transform: translate(3px, -3px);
}

.bm-guide-footer {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  max-width: var(--bm-max);
  margin: 0 auto;
  padding: 28px 24px 36px;
  border-top: 1px solid var(--bm-line);
  font-family: var(--vp-font-family-mono);
  font-size: 10px;
  letter-spacing: 0.04em;
  color: var(--vp-c-text-3);
}

.bm-guide-footer a {
  color: var(--vp-c-text-2);
  text-decoration: none;
}

.bm-guide-footer a:hover {
  color: var(--bm-accent-1);
}

@media (max-width: 760px) {
  .bm-guide-hero {
    grid-template-columns: 1fr;
    gap: 20px;
    padding: 36px 20px 26px;
  }

  .bm-guide-hero h1 {
    margin-top: 10px;
    font-size: clamp(38px, 12.5vw, 54px);
    line-height: 1;
  }

  .bm-guide-intro p {
    font-size: 14.5px;
    line-height: 1.55;
  }

  .bm-guide-count {
    margin-top: 9px;
  }

  .bm-guide-index {
    padding: 22px 20px 48px;
  }

  .bm-guide-grid {
    grid-template-columns: 1fr;
  }

  .bm-guide-card {
    min-height: 0;
    padding: 16px 18px 14px;
  }

  .bm-guide-card h2 {
    margin: 16px 0 5px;
    font-size: 18px;
    line-height: 1.3;
  }

  .bm-guide-card p {
    margin-bottom: 11px;
    font-size: 12.5px;
    line-height: 1.55;
  }

  .bm-index-more {
    font-size: 8.5px;
  }

  .bm-guide-footer {
    align-items: flex-start;
    flex-direction: column;
    gap: 8px;
    padding: 18px 20px 24px;
  }
}

@media (min-width: 761px) and (max-width: 1040px) {
  .bm-guide-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
