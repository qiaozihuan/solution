签到题放在 T4。。。

### Sol1

直接分块。

每个块维护所有前缀最大值，一些区间的 tag。

对于 $op=1$，可以直接类似普通单调栈，从后往前。然而不能每个元素都放进来，否则复杂度爆炸。

于是可以发现每次一个段内的前缀最大值最后剩下的编号是一段后缀，我们单调栈内就维护每一段的后缀，然后每次前面弹栈就删掉一段二分删掉一段前缀。

$op=2$ 与 $op=3$ 都是平凡的，与正常分块操作一样。

于是复杂度瓶颈在于 $op=1$ 的 $O(q \sqrt{n} \log n)$，可以获得 35pts。

考虑优化掉 $\log n$，可以想办法优化掉弹栈的过程。

于是考虑每个块 $x$ ，设出其下一个最大值的块为 $jp_i$，这个 $jp_i$ 明显不能一直往后找。于是我们查找 $x$ 的下一个最大值的块在不在 $x$ 后 $B$ 个块内的，如果在，就直接更新 $jp_x$；否则 $x$ 后 $B$ 个都没有可以接上的就是 $jp_x=B+1$。

考虑此时有了 $jp_x$，那么 $(x,jp_x)$ 这些块肯定没有用，可以打标记去掉这些块（不用加入单调栈）。

对于 $jp_x \not= B+1$，可以直接找到对应的块与弹掉多少值，不用二分。

对于 $jp_x =B+1$，容易发现最多有 $\frac{\sqrt{n}}{B}$ 个这样的块，可以直接二分。

于是 $op=1$ 的复杂度是 $O(\frac{\sqrt{n}}{B} \log n+\sqrt{n})$。

什么时候要改 $jp$？容易发现只有 $op=3$ 时，设 $l,r$ 所在的块为 $L,R$，则 $[L-B,L],[R-B,R]$ 要改，每次复杂度 $O(B(B+\log n))$。

反正这个东西在 $B=\log n$ 时是 $O(q\sqrt{n}+q\log^2n)$ 的美丽复杂度，肯定是可以过的。

::::info[code]

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1000000,B=700,LG=27;
int st[N/B+5][B+5],h[N+5],n;
int tp[N/B+5],ad[N/B+5],sf[N/B+5][B+5];
int L[N/B+5],R[N/B+5],sy[N+5];
int s[N+5],sum[N/B+5],jp[N/B+5][2];
int no[N/B+5],blo;
array<int,2> gt(int v,int x) 
{
    for(int i=1;x+i<=blo&&i<=LG;i++)
    {
        int p=x+i;
        if(v>=h[st[p][1]]+ad[p]) continue;
        int l=1,r=tp[p],as=0;
        while(l<=r)
        {
            int mid=(l+r)/2;
            if(v>=h[st[p][mid]]+ad[p]) r=mid-1;
            else l=mid+1,as=mid;
        }
        return {p,as};
        break;
    }
    return {0,0};
}
void jump(int x)
{
    auto [u,v]=gt(ad[x]+h[st[x][1]],x);
    jp[x][0]=u,jp[x][1]=v;
}
void cg(int x)
{
    sf[x][tp[x]+1]=0;
    for(int i=tp[x];i>=1;i--)
    {
        sf[x][i]+=sf[x][i+1];
        s[st[x][i]]+=sf[x][i];
    }
    tp[x]=0,sum[x]=0;
    for(int i=R[x];i>=L[x];i--)
    {
        h[i]+=ad[x];
        while(tp[x]&&h[st[x][tp[x]]]<=h[i]) tp[x]--;
        st[x][++tp[x]]=i,sum[x]+=s[i];
        sf[x][tp[x]]=0;
    }
    ad[x]=0;
}
int TP,ST[N+5][2];
vector<int> tower_events(vector<signed> H,vector<vector<signed>> e)
{
    n=H.size();
    for(int i=1;i<=n;i++) h[i]=H[i-1];
    for(int l=1;l<=n;l++)
    {
        int r=min(n,l+B-1);
        blo++,L[blo]=l,R[blo]=r;
        for(int j=l;j<=r;j++) sy[j]=blo;
        l=r,cg(blo);
    }
    for(int i=1;i<=blo;i++) jump(i);
    int q=e.size();
    vector<int> awr;
    for(int u=0;u<q;u++)
    {
        int op=e[u].size();
        if(op==1)
        {
            int I=e[u][0]+1,nw=sy[I];
            TP=0;
            for(int i=blo;i>nw;i--)
            {
                if(jp[i][0]) no[i]--,no[jp[i][0]-1]++;
                else no[i]--,no[min(blo,i+LG)]++;
            }
            int mx=0;
            for(int i=I;i<=R[nw];i++)
            {
                if(h[i]>h[mx]) mx=i;
            }
            auto [a1,a2]=gt(ad[nw]+h[mx],nw);
            if(a1) no[nw]--,no[a1-1]++;
            else no[nw]--,no[min(blo,nw+LG)]++;
            for(int i=blo;i>nw;i--)
            {
                no[i]+=no[i+1];
                if(no[i]) continue;
                if(!jp[i][0])
                {
                    while(TP)
                    {
                        int ls=ST[TP][0];
                        if(h[st[i][1]]+ad[i]>=h[st[ls][1]]+ad[ls]){TP--;continue;}
                        int l=1,r=ST[TP][1],as=0;
                        while(l<=r)
                        {
                            int mid=(l+r)/2;
                            if(h[st[i][1]]+ad[i]>=h[st[ls][mid]]+ad[ls]) r=mid-1;
                            else l=mid+1,as=mid;
                        }
                        ST[TP][1]=as;
                        break;
                    }
                }
                else
                {
                    while(TP)
                    {
                        if(ST[TP][0]!=jp[i][0]) TP--;
                        else
                        {
                            ST[TP][1]=jp[i][1];
                            break;
                        }
                    }
                }
                ST[++TP][0]=i,ST[TP][1]=tp[i];
            }
            for(int i=mx;i>=I;i--)
            {
                while(TP)
                {
                    int ls=ST[TP][0];
                    if(!ls)
                    {
                        if(h[i]+ad[nw]>=h[ST[TP][1]]+ad[nw]) TP--;
                        else break;
                    }
                    else
                    {
                        if(h[i]+ad[nw]>=h[st[ls][1]]+ad[ls]){TP--;continue;}
                        int l=1,r=ST[TP][1],as=0;
                        while(l<=r)
                        {
                            int mid=(l+r)/2;
                            if(h[i]+ad[nw]>=h[st[ls][mid]]+ad[ls]) r=mid-1;
                            else l=mid+1,as=mid;
                        }
                        ST[TP][1]=as;
                        break;
                    }
                }
                ST[++TP][0]=0,ST[TP][1]=i;
            }
            for(int i=1;i<TP;i++)
            {
                int k=ST[i][0];
                if(!k)
                {
                    int w=ST[i][1]; 
                    s[w]++,sum[sy[w]]++;
                }
                else
                {
                    sf[k][ST[i][1]]++;
                    sum[k]+=ST[i][1];
                }
            }
            for(int i=nw;i<=blo;i++) no[i]=0;
        }
        else if(op==2)
        {
            int l=e[u][0]+1,r=e[u][1]+1,ans=0;
            cg(sy[l]);
            if(sy[l]==sy[r]) for(int i=l;i<=r;i++) ans+=s[i];
            else
            {
                cg(sy[r]);
                for(int i=l;i<=R[sy[l]];i++) ans+=s[i];
                for(int i=sy[l]+1;i<sy[r];i++) ans+=sum[i];
                for(int i=L[sy[r]];i<=r;i++) ans+=s[i];
            }
            awr.push_back(ans);
        }
        else if(op==3)
        {
            int l=e[u][0]+1,r=e[u][1]+1,v=e[u][2];
            if(sy[l]==sy[r])
            {
                for(int i=l;i<=r;i++) h[i]+=v;
                cg(sy[l]);
            }
            else
            {
                for(int i=l;i<=R[sy[l]];i++) h[i]+=v;
                for(int i=sy[l]+1;i<sy[r];i++) ad[i]+=v;
                for(int i=L[sy[r]];i<=r;i++) h[i]+=v;
                cg(sy[l]),cg(sy[r]);
            }
            for(int i=max(1ll,sy[l]-LG);i<=sy[l];i++) jump(i); 
            for(int i=max(1ll,sy[r]-LG);i<=sy[r];i++) jump(i);
        }
    }
    return awr;
}
//signed main() {
//    int N, Q;
//    cin >> N >> Q;
//    vector<signed> H(N);
//    vector<vector<signed>> E(Q);
//    for (auto &h : H) {
//        cin >> h;
//    }
//    for (auto &e : E) {
//        int t;
//        cin >> t;
//        e.resize(t);
//        for (auto &v : e) {
//            cin >> v;
//        }
//    }
//    vector<int> X = tower_events(H, E);
//    for (long long &x : X)
//        cout << x << "\n";
//    return 0;
//}
```

::::

### Sol2

警告警告：以下是我口胡的。

单侧递归线段树可以处理这一类与前后缀相关的问题。

考虑每个区间记 $hm$：$h$ 最大值；$c$：前缀最大值个数；$S$：区间 $s$ 和。

考虑最复杂的 push_up。

push_up：考虑 $ls$ 可以直接接到 $x$，但是 $rs$ 需要递归处理。

具体的，令 $w=hm_{ls}$，然后现在求解一个弹掉 $p \le w$ 的所有 $p$ 的问题。当现在在 $u$ 点：

* $hm_{ls}\le w$，左侧无贡献，直接递归右侧。

* $hm_{ls}>w$，此时右侧贡献一定，直接加入，递归左侧。

$op=3$ 的打 tag 是平凡的，考虑 $op=1$ 怎么维护。

每次相当于要给块内的 $\le w$ 的一段前缀最大值加 $1$ ，递归求解：

* $hm_{ls}\le w$，左侧无贡献，直接递归右侧。

* $hm_{ls}>w$，右侧一定有固定贡献，直接维护区间加的 tag，递归左侧。

代码懒了。
