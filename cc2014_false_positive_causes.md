# Causes of the CC2014 baseline false positives, as reviewed by the human
(authored by agents unless marked 🧑)

🧑 "compile a Minimal Bullet Tree with count and top-level category at the outmost level, then finer categories including what kind of site it is (e.g. product descriptions was a popular one)"
🧑 "We shall discuss what to include, but all should be in docs in the code repo"

the 20 CC2014 sites called MGT-dominant in at least one test split; the human labelled all 20 on 2026-10-15
- count = sites; "n/m" = flagged in n of the m splits where the site was a test site
- the human's labels differ from the agent's on 11 of 20
- data: `.runtime/false_positive_review/human_review.csv`, `sites_reviewed.csv`; keys `false_positives_reviewed.paper_stats.txt`
- cause definitions: `CAUSES` in `src/degentweb/classifying/body_swap_false_positive_review.py`

8 formulaic prose
- usual pattern of the genre or site; swapping the names gives another typical page
- 2 news
    - www.hydrogenfuelnews.com 9/17: short energy news
    - capitolcomments.blogs.theledger.com 2/18: newspaper politics blog
        - agent: none
- 2 product descriptions
    - www.laptopspec.net 4/16: laptop specification announcements
    - www.theonlineslots.com 1/14: slot-machine reviews
- 1 press releases and bestseller lists: www.stuartmarket.blogspot.com 1/14
- 1 job notices: www.recruitmentplug.com 3/16
- 1 how-to instructions: thatquilt.blogspot.com 2/11, quilt blocks
- 1 event notice: united-mutations.blogspot.com 1/15, music fan blog
    - 🧑 "Just one event notice has low score"
    - agent: none

4 encyclopedia-style knowledge
- text the scoring models have likely seen many times (belief, not tested)
- 1 how-to guides: ipodbackup.ipod-to-computer.net 10/16
    - 🧑 "Standard iPod guides"
    - agent: formulaic
- 1 medical information: themedicalcenterofplano.com 5/18
    - agent: formulaic
- 1 recipes: thenewloaf.com 4/12
    - 🧑 "thenewloaf.com is a recipe site, probably memorized"
    - agent: none
- 1 product descriptions: mobiputing.com 1/16
    - 🧑 "App description collection site"
    - agent: none

3 extracted boilerplate
- footer, disclaimer or navigation text the extractor kept as page text
- 2 product descriptions
    - shopping1.hp.com 13/13: HP shop
        - 🧑 "shopping1.hp.com is boilerplate text being extracted from the footnote"
        - agent: template
    - www.ybskin.com 5/12: cosmetics
        - agent: formulaic
- 1 search-phrase lists: www.xfreehosting.com 2/13, adult keywords
    - agent: pre-LLM machine text

2 template text repeated across pages
- measured: ≥50% of a page's word 5-grams recur on another page
- 2 product descriptions, one paragraph with the product name swapped
    - www.jeeps-for-sale.net 14/14
    - lawnmowersforsale.net 9/11

1 pre-LLM machine text
- 1 spam on a hijacked site: www.rockandball.com.ar 11/13
    - drug-sale word salad under an Argentine music site's URLs
    - 🧑 "Seems like a bad language model producing gibberish"

1 famous quotes
- 1 Bible: www.htmlbible.com 19/19
    - 🧑 "Bible is famous quotes"
    - agent: encyclopedia-style knowledge

1 low-diversity language
- 1 personal blog: thriftydecormom.blogspot.com 2/16, home decoration
    - 🧑 "a personal blog written like a children's book" … "We could call it formulaic but that's a stretch. It is low-diversity language"
    - agent: none

across causes, product descriptions = 7 of 20 sites

not counted: www.theofficeguide.com, office-supply buying guides
- flagged only as a training site
- formulaic, agent and human agree
