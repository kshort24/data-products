# Client prompt, received 2026-12-04 16:10 ET (verbatim; attached notebook scratch preserved below)

> Next on the docket is going to be an acquisition data product for Ramon Laureano who the Phillies just signed as an outfielder. This use case is
> somewhere between Gleyber Torres and Daulton Varsho in terms of detail. During the early validation steps, focus on the potential predictive use case
> that I have hinted at among the scratch work. Let's make sure that is well-scoped and planned before continuing since my forecasting function lacks
> the maturity of the rest of the agentic org.
>
> Work inside the C:\Users\Kellen\OneDrive\Documents\Python Scripts\MLB repository. This is the data plane. [...] Output should be well-governed and
> documented including receipts following the standards of this repository, but it should also follow the scouting-report skill for inspiration and
> other similar outputs produced in the MLB repository. Coding standards and guidelines of the data plane are important for maintaining fidelity. I
> expect the receipts to be written in a subfolder of the data-products directory [...] It should follow the 00_ to 07_ format of the other receipts in
> that directory. Include an estimate of token usage and time spent on the task. Frame this estimate as a bid for the work to be won by this specific
> agentic data product organization were it to compete for the business against other agentic data product organizations. However, for the sake of
> the exercise, consider the bid a winner for the RFP and proceed with the work.
>
> I would like to see a pdf report as an output and expect a fully governed package to be delivered. If it makes sense, I would like to explore an
> interactive dashboard as a delivery method. Other output types are acceptable too. Any other additions to the data product can be driven by the data
> product organization.

## Attached scratch (`ce53ae39-attachment.txt`, verbatim)

# Ramon Laureano
Traditionally hits lefties well. How many at-bats should he expect against LHPs in 2026 for the Phils? Assume he is in an Alec Bohm or J.T. type role? Maybe Casty?

Or let's assume that he would get 75% of the at-bats that those more regular righties get while get a slight bump over guys like... Edmundo? Or DHill or Bader or whoever the other RHB outfield bats have been since... 2022?

```python
pn = 'Laureano, Ramón'
df = rl = nphl[nphl.player_name == pn]

level = ['player_name'
         ,'stand'
         ,'game_year'
         #,'game_type' # Filtered out
        ]
kpis = ['pitches'
        ,'plate_apps'
        ,'games'
        ,'ba','obp','slg','ops','woba'
        ,'krate','bbrate'
        ,'hr_rate'
        ,'chase_rate'
        ,'whiff_rate'
        ,'avg_bat_speed'
        ,'fast_swing_rate'
        ,'barrel_rate'
        ,'hard_hit_rate'
       ]
z = nresults(level,df
            ).merge(df.groupby(level,as_index=False).agg(games = ('game_pk','nunique')
                                                        )
                    ,on = level, how = 'left', suffixes = ('','_gms')
                   ).merge(chase_rate(level,df)
                           ,on = level, how = 'left', suffixes = ('','_cr')
                          ).merge(whiff_rate(level,df)
                                  ,on = level, how = 'left', suffixes = ('','_wr')
                                 ).merge(fast_swing_rate(level,df)
                                         ,on = level, how = 'left', suffixes = ('','_fsr')
                                        ).merge(barrel_rate(level,df)
                                                ,on = level, how = 'left', suffixes = ('','_br')
                                               ).merge(hard_hit_rate(level,df)
                                                       ,on = level, how = 'left', suffixes = ('','_hh')
                                                      ).merge(avg_bat_speed(level,df)
                                                              ,on = level, how = 'left', suffixes = ('','_bs')
                                                             )
z[level+kpis].round(3)

level = ['player_name'
         ,'p_throws'
         ,'game_year'
         #,'game_type' # Filtered out
        ]
kpis = ['pitches'
        ,'plate_apps'
        ,'games'
        ,'ba','obp','slg','ops','woba'
        ,'krate','bbrate'
        ,'hr_rate'
        ,'chase_rate'
        ,'whiff_rate'
        ,'avg_bat_speed'
        ,'fast_swing_rate'
        ,'barrel_rate'
        ,'hard_hit_rate'
       ]
z = nresults(level,df
            ).merge(df.groupby(level,as_index=False).agg(games = ('game_pk','nunique')
                                                        )
                    ,on = level, how = 'left', suffixes = ('','_gms')
                   ).merge(chase_rate(level,df)
                           ,on = level, how = 'left', suffixes = ('','_cr')
                          ).merge(whiff_rate(level,df)
                                  ,on = level, how = 'left', suffixes = ('','_wr')
                                 ).merge(fast_swing_rate(level,df)
                                         ,on = level, how = 'left', suffixes = ('','_fsr')
                                        ).merge(barrel_rate(level,df)
                                                ,on = level, how = 'left', suffixes = ('','_br')
                                               ).merge(hard_hit_rate(level,df)
                                                       ,on = level, how = 'left', suffixes = ('','_hh')
                                                      ).merge(avg_bat_speed(level,df)
                                                              ,on = level, how = 'left', suffixes = ('','_bs')
                                                             )
z[level+kpis].round(3)

# Build a comp set for Laureano
ks_pns = ['Realmuto, J.T.'
       ,'Hoskins, Rhys'
       ,'Bohm, Alec'
       ,'Castellanos, Nick'
       ,'Hays, Austin'
       ,'Bader, Harrison'
       ,'Hill, Derek'
       ,'Sosa, Edmundo'
       #,'Kemp, Otto'
       #,'Merrifield, Whit'
       #,'Pache, Cristian'
       #,'Rojas, Johan'
       #,'Mccutchen, Andrew'
      ]

# Top 25 RHBs by plate appearances against LHP for the Phillies since 2021 (removed 2020 just to avoid the plate_apps shortfall.
pns = nresults('player_name'
               ,pos[(pos.stand == 'R') & (pos.p_throws == 'L') & (pos.game_year > 2020)]
              ).sort_values(by='plate_apps',ascending=False
                           ).head(25).player_name.tolist()
df = pd.concat([pos[(pos.player_name.isin(pns))&(pos.game_year > 2020)]
                ,nphl[nphl.player_name == pn]
               ])
df['rl_color'] = np.where(df.player_name == pn
                          ,"{} {}".format(pn.split(', ')[1]
                                          ,pn.split(', ')[0]
                                         )
                          ,"Context"
                         )
level = ['player_name'
         ,'game_year'
         ,'p_throws'
         ,'rl_color'
        ]
kpis = ['pitches'
        ,'plate_apps'
        ,'plate_apps_total'
        ,'lhp_pa_share'
        ,'ba','obp','slg'
        ,'ops'
        ,'woba'
        ,'hrs'
        ,'krate'
        ,'bbrate'
       ]
z = nresults(level,df
            ).merge(nresults([l for l in level if 'p_throws' not in l],df)
                    ,on = [l for l in level if 'p_throws' not in l]
                    ,how = 'right'
                    ,suffixes = ('','_total')
                   )
z['lhp_pa_share'] = z.plate_apps/z.plate_apps_total
zfig = z[z.p_throws == 'L'][level+kpis].round(3)
zfig

# There have been 67 player-seasons from Phillies RHB since 2021
fig = px.scatter(zfig
                 ,x='plate_apps_total'
                 ,y='lhp_pa_share'
                 ,color='rl_color'
                 ,title = "Share of PAs against LHP as a function of Total PAs"
                 ,subtitle = "67 Phillies RHB Player-Seasons since 2021. Highlight {} {}'s Career in the same time.".format(pn.split(', ')[1]
                                                                                                                            ,pn.split(', ')[0]
                                                                                                                           )
                 ,template = 'plotly_dark'
                 ,labels = data_dictionary | {'plate_apps_total' : 'Total PAs'
                                              ,'lhp_pa_share' : 'LHP PA %'
                                              ,'rl_color' : 'Highlight {} {}'.format(pn.split(', ')[1]
                                                                                       ,pn.split(', ')[0]
                                                                                      )
                                              ,'player_name' : 'RHB'
                                              ,'game_year' : 'Season'
                                             }
                 ,marginal_y = 'rug'
                 ,hover_data = ['player_name','game_year']
                )
fig.show()

# Ok, so this i sa fairly interesting graph.
# Ramon Laureano is not exactly getting a ton of at-bats against lefties in the last five years. At least not noticeably more than other Phillies regular RHBs.
# This is telling me that Laureano should expect to see a tick up in at-bats against LHP this year which could pose well for him

# Let's sign him for 350 or so Plate Appearances and say he could push 35% of those against LHP

125+225 # This is going to be my bad back of the envelope math.
# Sign Laureano up for 125 PAs against LHP and 225 PAs against RHP. What can I expect from him doing that?

df = nphl[(nphl.player_name == pn) & (nphl.game_type == 'R')]
level = ['player_name'
         ,'p_throws'
         ,'game_year'
         #,'game_type' # Filtered out
        ]
kpis = ['pitches'
        ,'plate_apps'
       #,'games'
        ,'ba','obp','slg','ops','woba'
        ,'krate','bbrate'
        #,'hr_rate'
        #,'chase_rate'
        #,'whiff_rate'
        ,'barrel_rate'
        ,'hard_hit_rate'
        ,'avg_bat_speed'
        ,'fast_swing_rate'
        ,'ideal_aa_rate'
       ]
z = nresults(level,df
            ).merge(df.groupby(level,as_index=False).agg(games = ('game_pk','nunique')
                                                        )
                    ,on = level, how = 'left', suffixes = ('','_gms')
                   ).merge(chase_rate(level,df)
                           ,on = level, how = 'left', suffixes = ('','_cr')
                          ).merge(whiff_rate(level,df)
                                  ,on = level, how = 'left', suffixes = ('','_wr')
                                 ).merge(fast_swing_rate(level,df)
                                         ,on = level, how = 'left', suffixes = ('','_fsr')
                                        ).merge(barrel_rate(level,df)
                                                ,on = level, how = 'left', suffixes = ('','_br')
                                               ).merge(hard_hit_rate(level,df)
                                                       ,on = level, how = 'left', suffixes = ('','_hh')
                                                      ).merge(avg_bat_speed(level,df)
                                                              ,on = level, how = 'left', suffixes = ('','_bs')
                                                             ).merge(ideal_aa_rate(level,df)
                                                                     ,on = level, how = 'left', suffixes = ('','_iaa')
                                                                    )
z[z.p_throws == 'L'][level+kpis].round(3)

# Based solely off his historical performance, give me an idea of what kind of hitter I can reasonably expect him to be if I slot him in for 125 PAs against LHP and 225 against RHP next year
# Also expect him to hit with runners on base X% of the time and RISP X% of the time? At least when considering run creation? 

# Make this spray chart cleaner and let me know if there is a story hidden within
# I am thinking he does not hit the ball to the middle of the field very much

level = ['player_name'
         ,'game_year'
        ]
df = nphl[(nphl.player_name == pn)&(nphl.game_year > 2017)&(nphl.type == 'X')]
df['hit_direction_col'] = hit_direction(level,df)
fig = px.scatter(df.sort_values(by='game_year')
                 ,x='loc_x'
                 ,y='loc_y'
                 ,color='hit_direction_col'
                 ,facet_col = 'game_year'
                 ,facet_col_wrap=3
                 ,template = 'plotly_dark'
                 ,title = "{} {} Spray Charts".format(pn.split(', ')[1]
                                                               ,pn.split(', ')[0]
                                                              )
                 ,subtitle = "He does not appear to hit the ball into the middle of the field very much?"
                )
fig.show()

# Just a random high-velo check?
df = nphl[(nphl.player_name == pn)&(nphl.pitch_type.isin(['FF','SI']))]
df['high_velo'] = np.where(df.release_speed >= 95
                           ,"95+ mph"
                           ,"Less than 95 mph"
                          )
level = ['player_name'
         ,'high_velo'
        ]
kpis = ['pitches'
        ,'swing_rate'
        ,'whiff_rate'
        ,'chase_rate'
        ,'hard_hit_rate'
        ,'barrel_rate'
        ,'woba'
        ,'ops'
       ]
z = nresults(level,df
            ).merge(whiff_rate(level,df)
                    ,on = level, how = 'left', suffixes = ('','_wr')
                   ).merge(chase_rate(level,df)
                           ,on = level, how = 'left', suffixes = ('','_cr')
                          ).merge(hard_hit_rate(level,df)
                                  ,on = level, how = 'left', suffixes = ('','_hh')
                                 ).merge(barrel_rate(level,df)
                                         ,on = level, how = 'left', suffixes = ('','_br')
                                        )
z['swing_rate'] = z.swings/z.pitches
z[level+kpis].round(3)
# It doesn't seem like a huge wOBA nor OPS decline on high velo and he is still above average

# Just a random high-velo check?
df = nphl[(nphl.player_name == pn)&(nphl.pitch_type.isin(['FF','SI']))]
df['high_velo'] = np.where(df.release_speed >= 96
                           ,"96+ mph"
                           ,"Less than 96 mph"
                          )
level = ['player_name'
         ,'high_velo'
        ]
kpis = ['pitches'
        ,'swing_rate'
        ,'whiff_rate'
        ,'chase_rate'
        ,'hard_hit_rate'
        ,'barrel_rate'
        ,'woba'
        ,'ops'
       ]
z = nresults(level,df
            ).merge(whiff_rate(level,df)
                    ,on = level, how = 'left', suffixes = ('','_wr')
                   ).merge(chase_rate(level,df)
                           ,on = level, how = 'left', suffixes = ('','_cr')
                          ).merge(hard_hit_rate(level,df)
                                  ,on = level, how = 'left', suffixes = ('','_hh')
                                 ).merge(barrel_rate(level,df)
                                         ,on = level, how = 'left', suffixes = ('','_br')
                                        )
z['swing_rate'] = z.swings/z.pitches
z[level+kpis].round(3)
# But slide that up to 96 mph and feels more substantial. Still might be pretty good relative to others in my dataset?

# He can hit the ball pretty hard. Clean up this graph and toss it in there too, why not?
fig = px.box(nphl[(nphl.player_name == pn)&(nphl.type == 'X')].sort_values(by='game_year')
             ,x='game_year'
             ,y='launch_speed'
            )
fig.show()
```