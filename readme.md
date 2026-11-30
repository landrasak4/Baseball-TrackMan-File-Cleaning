# Baseball TrackMan File Post-Game Cleaning


## Introduction

Ahead of the 2015 MLB season, TrackMan, a company that at the time
specialized in high speed golf cameras and data tracking, sent every MLB
team a TrackMan system that could do the same for baseball. This was a
hit, and in the years that followed college, amateur, and minor league
teams started getting their own TrackMan systems. As we heading into the
2027 season, nearly every DI team (and even some DII and DIII teams)
have at least one TrackMan system that they used to compile data on
their own players.

The way TrackMan works is that every individual play of the game (i.e.,
each pitch) is one additional row in a CSV file. This CSV file is then
exported out to all coaches and analysts at the end of the game. The CSV
file that is exported is pretty raw and cluttered at the time of
downloading. This project will be exploring taking a raw TrackMan file
from the end of the game, cleaning it up to make the data inside
presentable, and then creating visualizations that map out player
performance from the game.

As a note, since the TrackMan file being used in this project is from a
real NCAA baseball game, every instance of a player name/ID or team
name/ID has been anonymized.

## About the Data

This file has 182 columns, although for the sake of this project we will
only be focusing on around 20-30 of them that will be useful for what we
are looking at.

The data in this file can be expressed in three distinct categories. The
first is the just the identifiying columns. Player and Team names and
IDs, as well as information about the player, what inning it is in, etc.
Just stats that tell us who is currently playing, which will be used to
group later. The second category is the pitching statistics. Some
metrics that are caught for pitchers are pitch speed, the pitch type
(manually put in), spin rate, and how much the pitch moved horizontally
and vertically. Since TrackMan tracks pitch-by-pitch, then every single
row should have pitch data. The third and final category are the hitting
metrics. These would be things like exit velocity, launch angle, and
distance. Unlike the pitching statistics, not every row can have hitting
data, because not every pitch is put in play.

``` python
import pandas as pd
file = pd.read_csv("~/Downloads/trackman.csv")
file.head()
file.shape
```

    (320, 182)

## Cleaning & Visualizing

With this project, we will be cleaning the data as needed for what we
are trying to accomplish. There isn’t that much in this file that would
need to be cleaned before hand, but there are somethings that we would
need to clean for each use case.

1.  Pitch Movement Plots

The first visualization we will be creating is a pitch movement plot.
This is essentially a graphic that visualizes how much a players pitches
were moving in each direction. We are just looking at one game worth of
data here, but in a real setting, this is important to see 1. Simply how
much the pitches are actually moving for the pitcher, and 2. It can be
compared to previous games. For example, if a pitcher is trying out a
new grip, we can use this plot to measure out how much exactly how much
more (or less) the pitch is moving.

The first thing I did was create a seperate dataframe with my teams
pitchers. To do this, I simply filtered the dataframe to look at pitches
from only when my team was on the mound.

Then I created another smaller dataframe using group aggregation. The
idea here was that was to just get a smaller dashboard object that just
has the stats right in front of us that would be easy to get and read. I
created two variables, one for the horizontal break and one for the
veritical break. I didn’t want to pivot this graph, since it would make
sense here that the horizontal break and induced vertical break are
right next to each other for each pitch for each pitcher.

Lastly was the pitch movement plot. This plot is a seaborn scatterplot
inside of a for loop. There are two elements of the for loop. The x
represents the name of the name of the pitcher and is used for the
titles. The y is just a blanket name for the data. I set the hue equal
to the pitch type, so each different cluster of pitches is labled. Then
after some more formatting of it, we get one pitch plot for each pitcher
so we can see how much all of their pitches were moving this game.

``` python
pitchers = file[(file['PitcherTeam'] == 'Team1')]



import matplotlib.pyplot as plt
import seaborn as sns

sns.set_style('whitegrid')
for x, y in pitchers.groupby('Pitcher'):
    sns.scatterplot(data = y, x = 'HorzBreak', y = 'InducedVertBreak',
                    hue = 'TaggedPitchType')
    plt.axhline(0, color = 'black', linewidth = 1)
    plt.axvline(0, color = 'black', linewidth = 1)
    plt.xlim(-20, 25)
    plt.ylim(-20, 25)
    plt.title(x)
    plt.show()
```

![](readme_files/figure-commonmark/cell-3-output-1.png)

![](readme_files/figure-commonmark/cell-3-output-2.png)

![](readme_files/figure-commonmark/cell-3-output-3.png)

2.  Average Pitch Speed and Spin

This is simply looking display the average metrics of a pitchers
pitches, much like how they would appear in a dashboard. To do this, I
did named aggregation and made two statistics. One was just the average
pitch velocity, the second was just the average pitch spin rate.
Relatively basic.

When I got took the aggregation, all of the pitches were stacked on top
of each other in one row, which meant they were repeating multiple times
down that column. With that being the case, I wanted to put each pitch
type in its own column. To do this, I decided to pivot it with the index
mean each pitcher, and the columns being the pitch types. The values
were then the spin rate and the velocity, and both of them were
seperated within different columns.

``` python
pitches = pitchers.groupby(['Pitcher', 'TaggedPitchType']).agg(
    average_velocity = ('RelSpeed', 'mean'),
    average_spin = ('SpinRate', 'mean')
).round(1)

pitches.pivot_table(index = 'Pitcher', columns = 'TaggedPitchType')
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead tr th {
        text-align: left;
    }
&#10;    .dataframe thead tr:last-of-type th {
        text-align: right;
    }
</style>

<table class="dataframe" data-quarto-postprocess="true" data-border="1">
<thead>
<tr>
<th data-quarto-table-cell-role="th"></th>
<th colspan="5" data-quarto-table-cell-role="th"
data-halign="left">average_spin</th>
<th colspan="5" data-quarto-table-cell-role="th"
data-halign="left">average_velocity</th>
</tr>
<tr>
<th data-quarto-table-cell-role="th">TaggedPitchType</th>
<th data-quarto-table-cell-role="th">ChangeUp</th>
<th data-quarto-table-cell-role="th">Cutter</th>
<th data-quarto-table-cell-role="th">Fastball</th>
<th data-quarto-table-cell-role="th">Sinker</th>
<th data-quarto-table-cell-role="th">Slider</th>
<th data-quarto-table-cell-role="th">ChangeUp</th>
<th data-quarto-table-cell-role="th">Cutter</th>
<th data-quarto-table-cell-role="th">Fastball</th>
<th data-quarto-table-cell-role="th">Sinker</th>
<th data-quarto-table-cell-role="th">Slider</th>
</tr>
<tr>
<th data-quarto-table-cell-role="th">Pitcher</th>
<th data-quarto-table-cell-role="th"></th>
<th data-quarto-table-cell-role="th"></th>
<th data-quarto-table-cell-role="th"></th>
<th data-quarto-table-cell-role="th"></th>
<th data-quarto-table-cell-role="th"></th>
<th data-quarto-table-cell-role="th"></th>
<th data-quarto-table-cell-role="th"></th>
<th data-quarto-table-cell-role="th"></th>
<th data-quarto-table-cell-role="th"></th>
<th data-quarto-table-cell-role="th"></th>
</tr>
</thead>
<tbody>
<tr>
<td data-quarto-table-cell-role="th">Team1_Pitcher1</td>
<td>1866.6</td>
<td>NaN</td>
<td>2142.4</td>
<td>NaN</td>
<td>2448.0</td>
<td>80.8</td>
<td>NaN</td>
<td>89.5</td>
<td>NaN</td>
<td>79.0</td>
</tr>
<tr>
<td data-quarto-table-cell-role="th">Team1_Pitcher2</td>
<td>1979.4</td>
<td>2275.8</td>
<td>2229.6</td>
<td>2166.0</td>
<td>2391.8</td>
<td>82.1</td>
<td>85.8</td>
<td>87.0</td>
<td>88.9</td>
<td>78.7</td>
</tr>
<tr>
<td data-quarto-table-cell-role="th">Team1_Pitcher3</td>
<td>2000.3</td>
<td>NaN</td>
<td>2328.4</td>
<td>NaN</td>
<td>2021.2</td>
<td>80.6</td>
<td>NaN</td>
<td>89.7</td>
<td>NaN</td>
<td>80.9</td>
</tr>
</tbody>
</table>

</div>

3.  Velocity as the game goes along

This next section will be for creating a visualizaiton of our starting
pitchers pitch speed as the game goes on. If we know that our starting
pitcher’s velocity starts to tail off in a certain inning, then that
gives us more information on when to pull him out of the game.

First I filtered it to give me the starting pitcher. I did this by using
an iloc and retrieving the name of the pitcher in the first row of the
dataset.

Then I did another named aggregation. For this one, I only needed one
metric which was the average velocity for each pitch as the game goes
on. This will let me plot out how the pitches velocity changes as the
game goes on. To do that, I used a seaborn line chart that was seperated
by pitch type, and had the x variable as the inning so we can look at it
as the inning increases. From this graph, we can see that all of this
pitchers pitches are trending downward as the game goes on. we can see
that his changeup and slider start trending downward in the third
inning, while his fastball starts getting slower in the fifth inning,
which are good pieces of information to know when having to make a
decision on him.

``` python
starter = pitchers[pitchers['Pitcher'] == pitchers['Pitcher'].iloc[0]]

starter_pitches = starter.groupby(['Inning', 'TaggedPitchType']).agg(
    average_velocity = ('RelSpeed', 'mean')
)


sns.lineplot(data = starter_pitches, x = 'Inning', y = 'average_velocity',
             hue = 'TaggedPitchType', marker = 'o')
plt.xlabel('Inning')
plt.ylabel('Average Velocity (MPH)')
plt.title('Trending Average Pitch Speed for Pitcher1')
plt.show()
```

![](readme_files/figure-commonmark/cell-5-output-1.png)

4.  Strikezone

This next plot is on how much control a pitcher had on the day. It is
going to look at how well a pitcher was doing at throwing strikes. We
are going to have every pitch overlayed on top of a strikezone we create
as a graph.

The first thing I did was create a variable that showed if the pitch was
a ball or a strike, as there isn’t one inherently in the CSV file. I
first created a list with every value of the pitch called variable that
results in a strike. Then I ran a loop, and said that if the value was
found in that list, then it is a strike. Then I put the results of that
new list into the dataset.

I then made another small dataframe using group aggregation. Before I
did that, I created another column that puts strikes as 1s and balls as
0s, so I could do aggregate functions on them. We are looking at the
total pitches thrown, how many strikes they threw, and then then
percentage of pitches they threw for strikes, which gives us an idea of
how they were doing before looking at any plots.

To plot this out, I did something similarly to what we did earlier,
which was a for loop that prints out one graph for each different
pitcher. I looked up what I could do to get a strikezone on there, and
it came up with using patches from matplotlib. I made a patch that had
the dimensions of a normal strikezone in baseball, so that we can have
all the pitches on it and see where they were or how far away they were
from the strikezone. This also seperated it by strikes and balls as
well, so we can even see pitches outside the strikezone that were still
called strikes by the umpire, or swung at.

``` python
strikes = ['StrikeSwinging', 'StrikeCalled', 'InPlay', 'FoulBallNotFieldable']

results = []
for x in pitchers['PitchCall']:
    if x in strikes:
        results.append('Strike')
    else:
        results.append('Ball')
pitchers['Results'] = results


pitchers['Strike'] = pitchers['Results'] == 'Strike'

pitchers.groupby('Pitcher').agg(
    total_pitches = ('Results', 'count'),
    strikes_thrown = ('Strike', 'sum'),
    strike_pct = ('Strike', 'mean')
).round(2)

import matplotlib.patches as patches

for x, y in pitchers.groupby('Pitcher'):
    sns.scatterplot(data = y, x = 'PlateLocSide', y = 'PlateLocHeight',
    hue = 'Results')
    zone = patches.Rectangle((-0.83, 1.38), 1.66, 2.24,
                         fill = False, edgecolor = 'black', linewidth = 2)
    plt.gca().add_patch(zone)
    plt.xlim(-2.5, 2.5)
    plt.ylim(0, 5)
    plt.xlabel('')
    plt.ylabel('')
    plt.title(x)
    plt.show()
```

    C:\Users\Lucas\AppData\Local\Temp\ipykernel_20296\1956942140.py:9: PerformanceWarning: DataFrame is highly fragmented.  This is usually the result of calling `frame.insert` many times, which has poor performance.  Consider joining all columns at once using pd.concat(axis=1) instead. To get a de-fragmented frame, use `newframe = frame.copy()`
      pitchers['Results'] = results
    C:\Users\Lucas\AppData\Local\Temp\ipykernel_20296\1956942140.py:12: PerformanceWarning: DataFrame is highly fragmented.  This is usually the result of calling `frame.insert` many times, which has poor performance.  Consider joining all columns at once using pd.concat(axis=1) instead. To get a de-fragmented frame, use `newframe = frame.copy()`
      pitchers['Strike'] = pitchers['Results'] == 'Strike'

![](readme_files/figure-commonmark/cell-6-output-2.png)

![](readme_files/figure-commonmark/cell-6-output-3.png)

![](readme_files/figure-commonmark/cell-6-output-4.png)

5.  Hitter Metrics

This section is just on getting some general metrics for our hitters,
similar to what we hvae been doing up above. This is just to get us an
idea of how our hitters performed this game.

The first thing we need to do is filter our dataset down to where the
hitters are on my team. A very similar process to what I did earlier
with the pitchers.

I created statistics here that represented different exit velocity
statistics for a player in a game.

``` python
hitters = file[file['BatterTeam'] == 'Team1']

hitters.groupby('Batter').agg(
    pitches_seen = ('PitchNo', 'count'),
    avg_exit_velocity = ('ExitSpeed', 'mean'),
    max_exit_velocity = ('ExitSpeed', 'max'),
        avg_launch_angle = ('Angle', 'mean'),
    avg_distance = ('Distance', 'mean'),
    max_distance = ('Distance', 'max'),
    ).round(1)
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | pitches_seen | avg_exit_velocity | max_exit_velocity | avg_launch_angle | avg_distance | max_distance |
|----|----|----|----|----|----|----|
| Batter |  |  |  |  |  |  |
| Team1_Batter1 | 23 | 78.9 | 97.0 | 27.6 | 216.8 | 343.4 |
| Team1_Batter2 | 28 | 81.3 | 96.4 | 30.2 | 163.6 | 281.7 |
| Team1_Batter3 | 13 | 82.1 | 99.9 | 9.9 | 132.8 | 307.5 |
| Team1_Batter4 | 17 | 63.4 | 98.2 | 30.3 | 151.5 | 245.6 |
| Team1_Batter5 | 16 | 73.3 | 79.9 | 23.5 | 209.1 | 262.2 |
| Team1_Batter6 | 19 | 82.5 | 97.5 | 28.0 | 115.6 | 219.2 |
| Team1_Batter7 | 25 | 75.4 | 93.2 | 38.3 | 168.1 | 315.1 |
| Team1_Batter8 | 17 | 78.5 | 86.6 | 17.1 | 166.2 | 295.6 |
| Team1_Batter9 | 16 | 63.4 | 96.7 | 30.4 | 115.7 | 214.0 |

</div>

6.  Hitter Swing Decisions

The final visualization for this project will be looking at hitter swing
decisions. This will follow a similar order as we did for part 4 with
the pitching strikezone.

I created a list that has all of the swinging events, then created
another emppy list and ran it through a for loop again. Then I did some
named aggregation to look at some statistics. I looked at pitches seen
again, then the number of swings they took and the percent of pitches
they swung at this game.

Then I plotted out another strikezone graph, but this time for hitters.
It plots one out for every hitter in the lineup. There are only 9 plots
here since there were no offensive substitutions this game, but this can
handle creating more than 9 plots if needed.

``` python
swings = ['Strike Swinging', 'FoulBallNotFieldable', 'InPlay']

decisions = []
for x in hitters['PitchCall']:
    if x in swings:
        decisions.append('Swing')
    else:
        decisions.append('Take')
hitters['Decision'] = decisions

hitters['Swing'] = (hitters['Decision'] == 'Swing')

hitters.groupby('Batter').agg(
    pitches_seen = ('PitchNo', 'count'),
    swings = ('Swing', 'sum'),
    swing_pct = ('Swing', 'mean')
).round(2)


for x, y in hitters.groupby('Batter'):
    sns.scatterplot(data = y, x = 'PlateLocSide', y = 'PlateLocHeight',
    hue = 'Decision')
    zone = patches.Rectangle((-0.83, 1.38), 1.66, 2.24,
                         fill = False, edgecolor = 'black', linewidth = 2)
    plt.gca().add_patch(zone)
    plt.xlim(-2.5, 2.5)
    plt.ylim(0, 5)
    plt.xlabel('')
    plt.ylabel('')
    plt.title(x)
    plt.show()
```

    C:\Users\Lucas\AppData\Local\Temp\ipykernel_20296\890828758.py:9: PerformanceWarning: DataFrame is highly fragmented.  This is usually the result of calling `frame.insert` many times, which has poor performance.  Consider joining all columns at once using pd.concat(axis=1) instead. To get a de-fragmented frame, use `newframe = frame.copy()`
      hitters['Decision'] = decisions
    C:\Users\Lucas\AppData\Local\Temp\ipykernel_20296\890828758.py:11: PerformanceWarning: DataFrame is highly fragmented.  This is usually the result of calling `frame.insert` many times, which has poor performance.  Consider joining all columns at once using pd.concat(axis=1) instead. To get a de-fragmented frame, use `newframe = frame.copy()`
      hitters['Swing'] = (hitters['Decision'] == 'Swing')

![](readme_files/figure-commonmark/cell-8-output-2.png)

![](readme_files/figure-commonmark/cell-8-output-3.png)

![](readme_files/figure-commonmark/cell-8-output-4.png)

![](readme_files/figure-commonmark/cell-8-output-5.png)

![](readme_files/figure-commonmark/cell-8-output-6.png)

![](readme_files/figure-commonmark/cell-8-output-7.png)

![](readme_files/figure-commonmark/cell-8-output-8.png)

![](readme_files/figure-commonmark/cell-8-output-9.png)

![](readme_files/figure-commonmark/cell-8-output-10.png)

## Conclusion

This concludes the project. The idea of this project was to take raw
TrackMan data, and manipulate it so I could get outputs that can be used
to make real decisions for a baseball team. I was able to get create
both pitching and hitting dataframes and visualizations that provide
insights on how a player is doing in a specific game. This is the kind
of thing that analysts do on college, amateur, and professional teams in
the real world, and I believe I was able to recreate the framework of
the kinds of things that they do from a job stanpoint.
