考虑朴素的优化是怎样的。

$O(nm^2)$ 次数的做法：先把所有团子放入一个序列中，每次从前往后扫，在保证至少存在一个“一流团子串”的情况下，贪心的把前面的团子删除，每次剩下的一定是一个“一流团子串”的集合。重复 $m$ 次即可得到答案。

考虑我们多算了什么，每轮都需要把前面的团子重新比较一遍次数太过浪费。考虑带 $\log$ 的优化，我们希望每个团子均摊被比较的次数少一些。

$O(nm\log m)$ 的做法：一开始一样，只不过把“一个”变为“$mid$ 个”（其中 $mid=\lfloor \frac m 2 \rfloor$），那第一次划分后，就可以得到两个集合，分别可以构成 $\lfloor \frac m 2 \rfloor$ 个和 $\lceil \frac m 2 \rceil$ 个“一流团子串”。两边分别递归下去，重复上述过程。当某个集合恰好为一个“一流团子串”即可返回一个答案。恰好 $\lfloor \log_2 m\rfloor$ 层，每层 $n$ 次比较，做到 $nm\lfloor \log_2 m\rfloor$ 次，可以通过。

```cpp
void calc(vector<int> pid,int now)
{
    if(now==1)
    {
        return Answer(pid),void();
    }
    int mid=now/2;
    vector<bool> vt(pid.size(),true); 
    function<bool()> check = [&] ()
    {
        vi pp;
        rep(i,0,pid.size()-1) if(vt[i]) pp.eb(pid[i]);
        return Query(pp)>=mid;
    };
    rep(i,0,pid.size()-1)
    {
        vt[i]=false;
        if(!check()) vt[i]=true;
    }
    vi vt1,vt2;
    rep(i,0,pid.size()-1)
    {
        if(vt[i]) vt1.eb(pid[i]);
        else vt2.eb(pid[i]);
    }
    calc(vt1,mid);
    calc(vt2,now-mid);
}
```
