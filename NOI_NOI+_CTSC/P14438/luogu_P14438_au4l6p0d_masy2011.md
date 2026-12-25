做法来自 @[Sonetto37](luogu://user/2055026)

提供一个不用建笛卡尔树的写法，十分没有细节。

考虑倍长序列，那么对于第 $i$ 个问题转化为在 $[i+1,i+n-1]$ 中维护 $l$，$r$，每次取较大的一个向内扩展，计算奇数次扩展的答案。

直接实现是 $O(n^2)$ 的。

考虑记忆化搜索，令 $[l,r,fl]$ 为 $[l,r]$ 中，现在是先/后手取的答案。

考虑直接交替扩展，每次二分出能一端扩展的最远点扩展，容易用 st 表和前缀和维护贡献。

发现加上记忆化后直接过了，我们声称复杂度是 $O(n\log n)$ 的，考虑证明。

建立原序列的小根笛卡尔树。$[l,r,fl]$ 中，若 $a_l>a_r$，新的左端点为 $l$ 右侧第一个小于 $a_r$ 的位置；若 $a_l<a_r$，情况对称。因此一次递归实际上是在“不断寻找下一个更小元素”的链上向前跳若干步。

这些链恰好对应笛卡尔树上的路径。对每个节点，其左侧路径为进入左儿子后连续走右儿子，右侧路径为进入右儿子后连续走左儿子。每次没有命中记忆化的 $[l,r,fl]$ 转移至少向前跨过一条这样的路径边。根据笛卡尔树的性质可以发现状态总和为 $O(n)$。

总复杂度 $O(n\log n)$。

那么这个做法的意义何在呢？可能是有些人模拟赛写个神秘“假算”直接通过了吧。

可能证明比较抽象，给一个 gpt 的[证明](https://www.luogu.com.cn/paste/ejbn3v49)，可以参考。

:::success[code]
```
long long gt(int l,int r,int fl)
{
	if(l>r) return 0;
	if(l==r) return fl*a[l];
	int tl=l,tr=r,tfl=fl;
	if(mp[l][fl].count(r)) return mp[l][fl][r];
	long long cnt=0;
    if(a[l]>a[r])
    {
        int L=l,R=r,an=l;
        while(L<=R)
        {
            int mid=(L+R)/2;
            if(ask(l,mid)>=a[r]) L=mid+1,an=mid;
            else R=mid-1;
        }
        int tan=an;
        if(fl)
        {
            an=an%2==l%2?an:an-1;
            if(l<=an) cnt+=s[an][l&1]-s[l-1][l&1];
        }
        else
        {
            an=an%2==l%2?an-1:an;
            if(l+1<=an) cnt+=s[an][l&1^1]-s[l][l&1^1];
        }
        fl^=(tan-l+1)&1,l=tan+1;
    }
    else
    {
        int L=l,R=r,an=r;
        while(L<=R)
        {
            int mid=(L+R)/2;
            if(ask(mid,r)>=a[l]) R=mid-1,an=mid;
            else L=mid+1;
        }
        int tan=an;
        if(fl)
        {
            an=an%2==r%2?an:an+1;
            if(an<=r) cnt+=s[r][r&1]-s[an-1][r&1];
        }
        else
        {
            an=an%2==r%2?an+1:an;
            if(an<=r-1) cnt+=s[r-1][r&1^1]-s[an-1][r&1^1];
        }
        fl^=(r-tan+1)&1,r=tan-1;
    }
    return mp[tl][tfl][tr]=cnt+gt(l,r,fl);
}
```
:::
