# Daulton Varsho
Holy cow, not sure I love it!

I think I am supposed to love his defense.

Ok, so let's breakdown a game plan. I have started with his performance by year (filtered to only the regular season which I don't always do.)

I want to see cumulative wOBA and cumulative OPS in those years as well as a table reporting some of the KPIs that I want to see

KPIs to include:
- Plate Apps
- Games
- AVG (Batting Average)
- OBP
- SLG
- OPS
- HRS
- Runs Created
- wRC+ (if possible?)
- wOBA
- K Rate
- BB Rate
- Hard Hit Rate
- Barrel Rate
- Max EV
- 90th Percentile EV

So, wow, 2025 was quite the season for Varsho. He only played in 64 regular season games, I believe there was an injury. He reached base at the lowest clip of his career. This is a guy who has never gotten on base from 30% of his plate appearances in a single season. But man oh man did he slug. A .556 slugging percentage would be the {}th percentile among Phillies player-seasons with at least 250 plate appearances since 2020(? should I do 2015?).

His 16.5% barrel rate is better than {}% of comparable player-seasons in the comp set. He also struck out more than ever in his career and walked the least he ever has. This all indicates he was up there to swing for the fences.

We will have to look at his approach in 2025 to validate some of these claims. I also want to look at the platoon splits next, especially given the glaring weakness of him being another lefty bat in an already very left-handed lineup.

```python
pn = 'Varsho, Daulton'
dv = nphl[nphl.player_name == pn]
df = dv[dv.game_type == 'R']
level = ['player_name'
         ,'stand'
         ,'game_year'
         #,'game_type' # Filtered out
        ]
kpis = [#'pitches'
        'plate_apps'
        ,'games'
        ,'ba','obp','slg','ops','woba'
        ,'krate','bbrate'
        ,'hr_rate'
        ,'hrs'
        ,'barrel_rate'
        ,'hard_hit_rate'
        ,'max_ev'
        #,'ev90'
        ,'runs_created'
        ,'rc_per_pa'
       ]
z = nresults(level,df
            ).merge(df.groupby(level,as_index=False).agg(games = ('game_pk','nunique')
                                                        )
                    ,on = level, how = 'left', suffixes = ('','_gms')
                   ).merge(barrel_rate(level,df)
                           ,on = level, how = 'left', suffixes = ('','_br')
                          ).merge(hard_hit_rate(level,df)
                                  ,on = level, how = 'left', suffixes = ('','_hh')
                                 ).merge(ev90(level,df)
                                         ,on = level, how = 'left', suffixes = ('','_ev90')
                                        ).merge(inds(level,df)
                                                ,on = level, how = 'left', suffixes = ('','_inds')
                                               ).merge(df[df.type == 'X'].groupby(level,as_index=False).agg(max_ev = ('launch_speed','max'))
                                                       ,on = level, how = 'left', suffixes = ('','_max_ev')
                                                      ).merge(runs_created(level,df)
                                                              ,on = level, how = 'left', suffixes = ('','_rc')
                                                             )
z['rc_per_pa'] = z.runs_created/z.plate_apps
z[level+kpis].round(3)
```

In terms of visuals, I want this table cleanedup and highlight some of the KPIs that were called out. Add that with the cumulative wOBA and OPS charts (unless something like SLG or HH % is better?)

Then put together a chart or two like this with context and grab some of the commentary that I have made

```python
cntxt = pd.concat([pos[pos.game_type == 'R']
                   ,nphl[(nphl.game_type == 'R')&(nphl.player_name == pn)]
                  ])
cntxt['dv_color'] = np.where(cntxt.player_name == pn
                             ,"{} {}".format(pn.split(', ')[1]
                                             ,pn.split(', ')[0]
                                            )
                             ,"Context"
                            )
level = ['player_name'
         ,'stand'
         ,'game_year'
         ,'dv_color'
         #,'game_type' # Filtered out
        ]
kpis = [#'pitches'
        'plate_apps'
        ,'games'
        ,'ba','obp','slg','ops','woba'
        ,'krate','bbrate'
        ,'hr_rate'
        ,'hrs'
        ,'barrel_rate'
        ,'hard_hit_rate'
        ,'max_ev'
        #,'ev90'
        ,'runs_created'
        ,'rc_per_pa'
       ]
zc = nresults(level,cntxt
            ).merge(cntxt.groupby(level,as_index=False).agg(games = ('game_pk','nunique')
                                                        )
                    ,on = level, how = 'left', suffixes = ('','_gms')
                   ).merge(barrel_rate(level,cntxt)
                           ,on = level, how = 'left', suffixes = ('','_br')
                          ).merge(hard_hit_rate(level,cntxt)
                                  ,on = level, how = 'left', suffixes = ('','_hh')
                                 ).merge(ev90(level,cntxt)
                                         ,on = level, how = 'left', suffixes = ('','_ev90')
                                        ).merge(inds(level,cntxt)
                                                ,on = level, how = 'left', suffixes = ('','_inds')
                                               ).merge(cntxt[cntxt.type == 'X'].groupby(level,as_index=False).agg(max_ev = ('launch_speed','max'))
                                                       ,on = level, how = 'left', suffixes = ('','_max_ev')
                                                      ).merge(runs_created(level,cntxt)
                                                              ,on = level, how = 'left', suffixes = ('','_rc')
                                                             )
zc['rc_per_pa'] = zc.runs_created/zc.plate_apps
zfig = zc[zc.plate_apps > 249][level+kpis].round(3)
fig = px.scatter(zfig
                 ,x='barrel_rate'
                 ,y='slg'
                 ,title = "Slugging Percentage as a function of Barrel Rate"
                 ,subtitle = "Highlight {} {} against Phillies player-seasons since 2015 with at least 250 PAs.".format(pn.split(', ')[1]
                                                                                                                        ,pn.split(', ')[0]
                                                                                                                       )
                 ,template = 'plotly_dark'
                 ,color='dv_color'
                 #,marginal_x = 'box'
                 #,marginal_y = 'histogram'
                 ,size='rc_per_pa'
                 ,labels = data_dictionary | {'dv_color' : 'Highlight {} {}'.format(pn.split(', ')[1]
                                                                                    ,pn.split(', ')[0]
                                                                                   )
                                              ,'rc_per_pa' : 'Runs Created per PA'
                                              ,'barrel_rate' : 'Barrel Rate'
                                             }
                 ,hover_data = level + kpis
                )
fig.add_hline(y=zc[(zc.game_year == 2025) & (zc.player_name == pn)].slg.unique()[0]
              ,line_dash = 'dot'
              ,annotation_text = "{} {} 2025 SLG: .{}".format(pn.split(', ')[1]
                                                             ,pn.split(', ')[0]
                                                             ,round(zc[(zc.game_year == 2025) & (zc.player_name == pn)].slg.unique()[0],3)
                                                            )
              ,annotation_position = 'bottom right'
             )
fig.add_vline(x=zc[(zc.game_year == 2025) & (zc.player_name == pn)].barrel_rate.unique()[0]
              ,line_dash = 'dot'
              ,annotation_text = "{} {} 2025 Barrel Rate: {}%".format(pn.split(', ')[1]
                                                             ,pn.split(', ')[0]
                                                             ,round(100*zc[(zc.game_year == 2025) & (zc.player_name == pn)].barrel_rate.unique()[0],1)
                                                            )
              ,annotation_position = 'top left'
             )
fig.show()
```

So this could still be contextualized as the percentiles, but it might be easier to just read this freaking graph. He had the third-highest slugging percentage in a single Phillies season with at least 250 PAs and the fifth-highest barrel rate. Wow.

Also, he was pretty bad in 2026 in both of those categories.

```python
# Look at Varsho's approach more or dig in to platoon splits?
# Started by comparing 2025 approach to the rest of his career.
df = dv[dv.game_type == 'R']
df['is_2025'] = np.where(df.game_year == 2025
                         ,"2025"
                         ,"Other years"
                        )
level = ['player_name'
         #,'stand'
         ,'is_2025'
        ]
kpis = ['pitches'
        ,'plate_apps'
        #,'games'
        ,'pitches_per_pa'
        ,'ba','obp','slg','ops','woba'
        ,'swing_rate'
        ,'chase_rate'
        ,'whiff_rate'
        ,'bbrate'
        ,'whiff_rate_iz'
        ,'contact_rate_ooz'
        #,'swing_rate_first_pitch'
        ,'pull_air_rate'
        ,'hard_hit_rate'
        ,'barrel_rate'
        ,'in_zone_rate'
       ]
z = nresults(level,df
            ).merge(barrel_rate(level,df)
                    ,on = level, how = 'left', suffixes = ('','_br')
                   ).merge(hard_hit_rate(level,df)
                           ,on = level, how = 'left', suffixes = ('','_hh')
                          ).merge(whiff_rate(level,df)
                                  ,on = level, how = 'left', suffixes = ('','_wr')
                                        ).merge(chase_rate(level,df)
                                                ,on = level, how = 'left', suffixes = ('','_cr')
                                               ).merge(whiff_rate(level,df[df.zone < 10])
                                                       ,on = level, how = 'left', suffixes = ('','_iz')
                                                      ).merge(whiff_rate(level,df[df.zone > 9])
                                                                         ,on = level, how = 'left', suffixes = ('','_ooz')
                                                             ).merge(whiff_rate(level,df[df.pitch_number == 1])
                                                                     ,on = level, how = 'left', suffixes = ('','_first_pitch')
                                                                    ).merge(pull_air_rate(level,df)
                                                                            ,on = level, how = 'left', suffixes = ('','_par')
                                                                           )
z['pitches_per_pa'] = z.pitches/z.plate_apps
z['contact_rate_ooz'] = 1-z.whiff_rate_ooz
z['swing_rate'] = z.swings/z.pitches
z['swing_rate_first_pitch'] = z.swings_first_pitch/z.plate_apps
z[level+kpis].round(3)

# Ok, so a few ways to separate out his approach in 2025 to the rest of his career
# Fewer pitches per plate appearance
# Also on base less!
# Swung significantly more (55% vs 50% for the rest of his career)
# Missed more (whiff rate up to 30% from 25%)
# Chased a bit more (31% vs 30%)
# Whiffed more in the zone
# Made less contact when he chased (out-of-zone contact down to 55% from 60% for the rest of his career)
# Over 31% of his balls in play where in the air to his pull side which is up from 26.5% for the rest of his career. 
# He also just saw more pitches in the zone.

# Claude usually visualizes this with the dots that are connected by lines to show the shift, I have a different approach?
zfig = z[level+kpis].round(3).sort_values(by='plate_apps',ascending=False)
for k in kpis:
    zfig['diff_{}'.format(k)] = zfig[k]-zfig[k].shift(1)
#zfig
diff_kpis = ['diff_pitches_per_pa'
             ,'diff_obp'
             ,'diff_swing_rate'
             ,'diff_chase_rate'
             ,'diff_whiff_rate'
             ,'diff_whiff_rate_iz'
             ,'diff_contact_rate_ooz'
             ,'diff_pull_air_rate'
             ,'diff_in_zone_rate'
            ]

#zfig['color_discrete'] = np.where(
fig = px.bar(zfig[zfig.is_2025 == '2025'][level + diff_kpis]
             ,x=diff_kpis
             ,y='variable'
             ,template = 'plotly_dark'
             ,title = "Daulton Varsho level change from 2025 compared to the rest of his career"
             #
            )
fig.show()

# Ok so now I want to hand this to Claude and iterate on it. Consider if % change is better to show than level change
# Make the coloring and labels better
# "Clean it up"

# I will look at percent change here but that is it.
zfig = z[level+kpis].round(3).sort_values(by='plate_apps',ascending=False)
for k in kpis:
    zfig['diff_{}'.format(k)] = (zfig[k]/zfig[k].shift(1))-1
#zfig
diff_kpis = ['diff_pitches_per_pa'
             ,'diff_obp'
             ,'diff_swing_rate'
             ,'diff_chase_rate'
             ,'diff_whiff_rate'
             ,'diff_whiff_rate_iz'
             ,'diff_contact_rate_ooz'
             ,'diff_pull_air_rate'
             ,'diff_in_zone_rate'
            ]

#zfig['color_discrete'] = np.where(
fig = px.bar(zfig[zfig.is_2025 == '2025'][level + diff_kpis]
             ,x=diff_kpis
             ,y='variable'
             ,template = 'plotly_dark'
             ,title = "Daulton Varsho Percent Change from 2025 compared to the rest of his career"
             #
            )
fig.show()

# Adding in a spray chart bc I thought it could be cool.
fig = px.scatter(df[df.type == 'X'].sort_values(by='is_2025')
                 ,x='loc_x'
                 ,y='loc_y'
                 ,title = "{} {} Spray Chart of Balls in Play".format(pn.split(', ')[1]
                                                                      ,pn.split(', ')[0]
                                                                     )
                 ,subtitle = "Compare 2025 to the rest of his career"
                 ,template = 'plotly_dark'
                 ,facet_col = 'is_2025'
                 ,labels = data_dictionary | {'is_2025' : 'Comparison Year'
                                             }
                )
fig.show()

# Don't feel like this is as compelling unless I use better colors. Not sure the original spray chart is super compelling either.
fig = px.scatter(df[df.type == 'X'].sort_values(by='is_2025')
                 ,x='loc_x'
                 ,y='loc_y'
                 ,title = "{} {} Spray Chart of Balls in Play".format(pn.split(', ')[1]
                                                                      ,pn.split(', ')[0]
                                                                     )
                 ,subtitle = "Compare 2025 to the rest of his career"
                 ,template = 'plotly_dark'
                 ,color = 'is_2025'
                 ,labels = data_dictionary | {'is_2025' : 'Comparison Year'
                                             }
                )
fig.show()
```

Now it is time to look at his platoon splits. I will start with his career then do a 2025 vs career check and perhaps a 2026 check.

```python
# df is unchanged
level = ['player_name'
         ,'p_throws'
        ]
kpis = ['pitches'
        ,'plate_apps'
        #,'games'
        ,'ba','obp','slg','ops','woba'
        ,'krate','bbrate'
        ,'hr_rate'
        ,'hrs'
        ,'barrel_rate'
        ,'hard_hit_rate'
        ,'max_ev'
        #,'ev90'
        ,'runs_created'
        ,'rc_per_pa'
       ]
z = nresults(level,df
            ).merge(df.groupby(level,as_index=False).agg(games = ('game_pk','nunique')
                                                        )
                    ,on = level, how = 'left', suffixes = ('','_gms')
                   ).merge(barrel_rate(level,df)
                           ,on = level, how = 'left', suffixes = ('','_br')
                          ).merge(hard_hit_rate(level,df)
                                  ,on = level, how = 'left', suffixes = ('','_hh')
                                 ).merge(ev90(level,df)
                                         ,on = level, how = 'left', suffixes = ('','_ev90')
                                        ).merge(inds(level,df)
                                                ,on = level, how = 'left', suffixes = ('','_inds')
                                               ).merge(df[df.type == 'X'].groupby(level,as_index=False).agg(max_ev = ('launch_speed','max'))
                                                       ,on = level, how = 'left', suffixes = ('','_max_ev')
                                                      ).merge(runs_created(level,df)
                                                              ,on = level, how = 'left', suffixes = ('','_rc')
                                                             )
z['rc_per_pa'] = z.runs_created/z.plate_apps
z[level+kpis].round(3)

# First look says platoon splits are not good but not atrocious
# BA and OBP against lefties but he is not making as solid contact (SLG down, Barrel and Hard Hit Rate down, Homers down, etc.)

# So now we add in 2025 as a comp
# df is unchanged
level = ['player_name'
         ,'p_throws'
         ,'is_2025'
        ]
kpis = ['pitches'
        ,'plate_apps'
        #,'games'
        ,'ba','obp','slg','ops','woba'
        ,'krate','bbrate'
        ,'hr_rate'
        ,'hrs'
        ,'barrel_rate'
        ,'hard_hit_rate'
        ,'max_ev'
        #,'ev90'
        ,'runs_created'
        ,'rc_per_pa'
        ,'pa_share'
       ]
z = nresults(level,df
            ).merge(df.groupby(level,as_index=False).agg(games = ('game_pk','nunique')
                                                        )
                    ,on = level, how = 'left', suffixes = ('','_gms')
                   ).merge(barrel_rate(level,df)
                           ,on = level, how = 'left', suffixes = ('','_br')
                          ).merge(hard_hit_rate(level,df)
                                  ,on = level, how = 'left', suffixes = ('','_hh')
                                 ).merge(ev90(level,df)
                                         ,on = level, how = 'left', suffixes = ('','_ev90')
                                        ).merge(inds(level,df)
                                                ,on = level, how = 'left', suffixes = ('','_inds')
                                               ).merge(df[df.type == 'X'].groupby(level,as_index=False).agg(max_ev = ('launch_speed','max'))
                                                       ,on = level, how = 'left', suffixes = ('','_max_ev')
                                                      ).merge(runs_created(level,df)
                                                              ,on = level, how = 'left', suffixes = ('','_rc')
                                                             ).merge(nresults('is_2025',df)
                                                                     ,on = 'is_2025'
                                                                     ,how = 'right'
                                                                     ,suffixes = ('','_total')
                                                                    )
z['rc_per_pa'] = z.runs_created/z.plate_apps
z['pa_share'] = z.plate_apps/z.plate_apps_total
z[level+kpis].round(3).sort_values(by=['p_throws','plate_apps'])

# I will repeat the comparison for percent change and facet by pitcher handedness
zfig = z[level+kpis].round(3).sort_values(by=['p_throws','plate_apps'],ascending=False)
for k in kpis:
    zfig['diff_{}'.format(k)] = (zfig[k]/zfig[k].shift(1))-1
#zfig
diff_kpis = ['diff_pa_share'
             ,'diff_ba'
             ,'diff_obp'
             ,'diff_slg'
             ,'diff_ops'
             ,'diff_woba'
             ,'diff_hr_rate'
             ,'diff_barrel_rate'
             ,'diff_hard_hit_rate'
            ]

#zfig['color_discrete'] = np.where(
fig = px.bar(zfig[zfig.is_2025 == '2025'][level + diff_kpis]
             ,x=diff_kpis
             ,y='variable'
             ,template = 'plotly_dark'
             ,title = "Daulton Varsho Percent Change from 2025 compared to the rest of his career"
             ,facet_col = 'p_throws'
             ,subtitle = "So it roughly looks like he made more hard contact against lefties more in 2025 but the more significant gains were in his approach to righties."
            )
fig.show()
# Also he was shielded from lefties more? Might need to validate some of my math here.

# Ok before getting too deep into the weeds, this is where I tend to get lost
# I want to look at platoon splits but think I need to start looking at pitch groups too. Maybe I can do this for the last two years?

df = nphl[(nphl.player_name == pn) & (nphl.game_type == 'R') & (nphl.game_year > 2024)]
level = ['player_name'
         ,'game_year'
         ,'p_throws'
         #,'pitch_group'
        ]
kpis = ['pitches'
        ,'plate_apps'
        #,'games'
        ,'ba','obp','slg','ops','woba'
        ,'krate','bbrate'
        ,'hr_rate'
        ,'hrs'
        ,'barrel_rate'
        ,'hard_hit_rate'
        ,'max_ev'
        #,'ev90'
        ,'runs_created'
        ,'rc_per_pa'
        ,'pa_share'
       ]
z = nresults(level,df
            ).merge(df.groupby(level,as_index=False).agg(games = ('game_pk','nunique')
                                                        )
                    ,on = level, how = 'left', suffixes = ('','_gms')
                   ).merge(barrel_rate(level,df)
                           ,on = level, how = 'left', suffixes = ('','_br')
                          ).merge(hard_hit_rate(level,df)
                                  ,on = level, how = 'left', suffixes = ('','_hh')
                                 ).merge(ev90(level,df)
                                         ,on = level, how = 'left', suffixes = ('','_ev90')
                                        ).merge(inds(level,df)
                                                ,on = level, how = 'left', suffixes = ('','_inds')
                                               ).merge(df[df.type == 'X'].groupby(level,as_index=False).agg(max_ev = ('launch_speed','max'))
                                                       ,on = level, how = 'left', suffixes = ('','_max_ev')
                                                      ).merge(runs_created(level,df)
                                                              ,on = level, how = 'left', suffixes = ('','_rc')
                                                             ).merge(nresults('game_year',df)
                                                                     ,on = 'game_year'
                                                                     ,how = 'right'
                                                                     ,suffixes = ('','_total')
                                                                    )
z['rc_per_pa'] = z.runs_created/z.plate_apps
z['pa_share'] = z.plate_apps/z.plate_apps_total
z[level+kpis].round(3).sort_values(by=['p_throws','plate_apps'])

level = ['player_name'
         ,'game_year'
         ,'p_throws'
         ,'pitch_group'
        ]
kpis = ['pitches'
        ,'ba','obp','slg','ops'
        #,'woba'
        ,'krate','bbrate'
        ,'putaway_rate'
        ,'whiff_rate'
        ,'chase_rate'
        ,'hr_rate'
        ,'hrs'
        ,'barrel_rate'
        ,'hard_hit_rate'
        ,'plate_x'
        ,'plate_z'
        ,'usage'
       ]
z = nresults(level,df
            ).merge(barrel_rate(level,df)
                           ,on = level, how = 'left', suffixes = ('','_br')
                          ).merge(hard_hit_rate(level,df)
                                  ,on = level, how = 'left', suffixes = ('','_hh')
                                 ).merge(putaway_rate(level,df)
                                         ,on = level, how = 'left', suffixes = ('','_par')
                                        ).merge(whiff_rate(level,df)
                                                ,on = level, how = 'left', suffixes = ('','_wr')
                                               ).merge(chase_rate(level,df)
                                                       ,on = level, how = 'left', suffixes = ('','_cr')
                                                      ).merge(df.groupby(level,as_index=False).agg(plate_x = ('plate_x','mean')
                                                                                                   ,plate_z = ('plate_z','mean')
                                                                                                  )
                                                              ,on = level, how = 'left', suffixes = ('','_pm')
                                                             ).merge(nresults(['game_year','p_throws'],df)
                                                                     ,on = ['game_year','p_throws']
                                                                     ,how = 'right', suffixes = ('','_total')
                                                                    )
z['usage'] = z.pitches/z.pitches_total
z[z.pitch_group != 'Other'][level+kpis].round(3).sort_values(by=['p_throws','pitch_group','game_year'])

# Not a ton of difference in how he was pitched that stands out between these two years to me.
# So I removed the facet_row and want to explore a way to identify differences by pitch_group.
# Well revealing that actually tells me lefty breaking balls finished better against him in 2026
# And this was somewhat of a mistake since I still have the dots at the game_year grain
fig = px.scatter(z[z.pitch_group != 'Other'][level+kpis].round(3).sort_values(by=['p_throws','pitch_group','game_year'])
                 ,x='plate_x'
                 ,y='plate_z'
                 ,facet_col='p_throws'
                 #,facet_row = 'game_year'
                 ,title = "{} {} Pitch Map in 2025 and 2026".format(pn.split(', ')[1]
                                                                    ,pn.split(', ')[0]
                                                                   )
                 ,template = 'plotly_dark'
                 ,size='usage'
                 ,color='pitch_group'
                 ,hover_data = level + kpis
                 ,labels = data_dictionary | {'pitch_group' : 'Pitch Group'
                                             }
                )
fig.add_shape(type='rect'
              ,x0=-0.83,x1=0.83
              ,y0=df.sz_bot.mean(),y1=df.sz_top.mean()
              ,row='all',col='all'
             )
fig.show()

# LHP first
z[(z.p_throws == 'L')&(z.pitch_group != 'Other')][level+kpis].round(3).sort_values(by=['p_throws','pitch_group','game_year'])

# He chased more but whiffed less.
# Saw more breaking balls but actually barrel a couple and hit them harder?
# Fastballs less whiff but half the barrel rate

# Now RHP
z[(z.p_throws == 'R')&(z.pitch_group != 'Other')][level+kpis].round(3).sort_values(by=['p_throws','pitch_group','game_year'])

# He chased more but whiffed less except against offspeed.
# Offspeed seems to tell the story here
# ACtually hit breaking balls and fastballs a bit harder despite the steep drops in barrel rate
# Saw less offspeed, chased it more, couldn't hit it hard
# Still good but not as outrageous as he was in 2025 against it.
```

Ok, I have pretty much given up on this analysis, but some threads that could be interesting to pick up without inflating:
- Swing paths (bat speed, attack angle, etc.) against pitch groups/platoons in 2025 versus other years data are available
- pitch_type level analysis (i.e., get deeper in the grain than p_throws X pitch_group
- performance against high velocity (95+ mph Fastballs whether left or right)
- Directional hitting contextualized against other Phillies hitters (i.e., I was tipped off that he pulls the ball a lot and his pull air rate seemed pretty high)