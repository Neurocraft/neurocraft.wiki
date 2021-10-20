# Table of contents

- [1. Gazelle](#1-gazelle)
  - [1.1 Gazelle quick start](#11-gazelle-quick-start)
- [2. Coconi](#2-coconi)
  - [2.1 Load & Microtarget](#21-load--microtarget)
  - [2.2 Network Models](#22-network-models)
    - [2.2.1 Force Directed graphs models and Directionality](#221-force-directed-graphs-models-and-directionality)
    - [2.2.2 Nodal annotation in Graph Models](#222-nodal-annotation-in-graph-models)
    - [2.2.3  Graph Thresholding](#223--graph-thresholding)
    - [2.2.4 Propagation models](#224-propagation-models)
  - [2.3 Nodal Centrality](#23-nodal-centrality)
    - [2.3.1 Nodal Centrality Ranking](#231-nodal-centrality-ranking)
    - [2.3.2 Average Temporal Centrality](#232-average-temporal-centrality)
    - [2.3.3 Nodal Temporal Centrality](#233-nodal-temporal-centrality)
  - [2.4 Coconi Export](#24-coconi-export)
    - [2.4.1 Save Figure](#241-save-figure)


## 1. Gazelle

Gazelle is the app that will calculate synchronisation in the time-frequency domain across (a) a selected range of areas and (b) over selected annotations in the recording and (c) around a selected time window around those.

### 1.1 Event Loading

- Select file format (`{.cnt, .edf+}`, data files must include at least 10 annotations)
- Click `Load EEG events` to load your file from directory

A pop-up wizard will help you perform a, b and c above.
- In the middle column, select the type of event for analysis.
- In the right-hand column, you can further select events according to their elapsed time from recording onset.
- In the bottom, select the desired epoch window for analysis.

To construct a solid statistical basis for your analysis, You will then be required another two "baseline events". Ideally, baseline events are pre-annotated during EEG scoring so that they are (1) from background EEG activity (2) far from each other (ideally beginning and end of the recording).
- Click on `Load EEG baseline events`
- Select two events based on the 1, 2 criteria above
- Select all channels

### 1.2 Statistics

As a rule of thumb, a minimum of 1000 boostrap permutations is required for robust significance testing.
- Select the number of permutations for analysis
- Select level of significance

Hit calculate to get synchronisation maps. **This step may take from minutes to hours, depending on the sampling rate of the records and the number of selected channels.**

<img src="https://github.com/Neurocraft/neurocraft/blob/main/images/Gazelle_quickstart2.gif" width=70%>\

## 2. Coconi
After you have successfully calculated your connectivity maps, a `NGmeta.mat` file has been exported to your local directory. This file is consumed by Coconi and contains all the information for network meta-analysis.\

<img src="https://github.com/Neurocraft/neurocraft/blob/main/images/Flowchart.png" width=40%>


### 2.1 Load & Microtarget
- Add subject(s) to your analysis by clicking `Add`
- Start your analysis by clinkc `Load`

Microtargeting is all about looking for networks that are active in a specific frequency range (e.g. theta oscillations network) or time (e.g. pre-stimuli) range. In the `microtargetting` panel:
- Use the knob or value fields to target a specific frequency range.
- Use the knob or value fields to target a specific time range.

<img src="https://github.com/Neurocraft/neurocraft/blob/main/images/Gazelle_quickstart2.gif" width=70%>\

### 2.2 Network Models
There are two available options for network representation. In `heatmap` you can see analytically the connection strength between two areas coded in colour. Force Directed Model representations helps with understanding the positioning of each node within a network with respect to its relevant connections and centrality.
- Click on `model` tab.
- Select heatmap and the calculate to see connections and respective strength in colour density.
- Select force directed and calculate to see connections in lines, strength of connections in line width as well as positioning of nodes based on their interconnetedness status. 
<img src="">
<i>Fig 1. Treating the neurological conditions with drugs is like playing the piano using a sledgehammer.</i>

#### 2.2.1 Force Directed graphs models and Directionality

<img src="">
<i>Fig 1. Treating the neurological conditions with drugs is like playing the piano using a sledgehammer.</i>

#### 2.2.2 Nodal annotation in Graph Models 

<img src="">
<i>Fig 1. Treating the neurological conditions with drugs is like playing the piano using a sledgehammer.</i>

#### 2.2.3  Graph Thresholding


<img src="">
<i>Fig 1. Treating the neurological conditions with drugs is like playing the piano using a sledgehammer.</i>

#### 2.2.4 Propagation models

<img src="">
<i>Fig 1. Treating the neurological conditions with drugs is like playing the piano using a sledgehammer.</i>

### 2.3 Nodal Centrality

<img src="">
<i>Fig 1. Treating the neurological conditions with drugs is like playing the piano using a sledgehammer.</i>

#### 2.3.1 Nodal Centrality Ranking

<img src="https://www.mediafire.com/view/cmagt4zmz2aearb/Coconi_nodal_ranking.gif">
<i>Fig 1. Treating the neurological conditions with drugs is like playing the piano using a sledgehammer.</i>

#### 2.3.2 Average Temporal Centrality 

<img src="">
<i>Fig 1. Treating the neurological conditions with drugs is like playing the piano using a sledgehammer.</i>

#### 2.3.3 Nodal Temporal Centrality 

<img src="">
<i>Fig 1. Treating the neurological conditions with drugs is like playing the piano using a sledgehammer.</i>

### 2.4 Coconi Export

#### 2.4.1 Save Figure

<img src="">
<i>Fig 1. Treating the neurological conditions with drugs is like playing the piano using a sledgehammer.</i>


