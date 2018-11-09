if you are trying to get/set the speed of playback (including pausing) you want to access `playableDirector.playableGraph.GetRootPlayable(0).Set/GetSpeed`


> For timelines, the 0th root playable is the timeline playable that is controlling everything.
>
> Also, important to check for playableGraph.IsValid() before accessing it. If the playableDirector is not playing, it will not be valid.

via https://forum.unity.com/threads/pausing-director-from-playablebehaviour-will-not-allow-resume.526109/