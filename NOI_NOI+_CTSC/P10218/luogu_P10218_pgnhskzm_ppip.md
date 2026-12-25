[题目传送门](/problem/P10218)

首先将所有元素按照 $a$ 排序。现在 $a_1$ 即为最小的 $a$。

考虑钦定 $a_1$ 最终是加还是异或。无论是哪种，显然其它选择加的元素都大于等于最终的 $a_1$，所以可以将问题转化为删除 $b_i$ 之和不超过 $m$ 的一些元素，并选择一个 $x$ 使得剩下的数异或 $x$ 的最小值最大。

如果 $a_1$ 钦定为异或则等价不能删除 $a_1$。如果钦定为加则可以二分答案转化为任意删除，但是必须满足最终的 $x$ 大于等于 $mid-a_1$。这两个问题都可以通过 trie 树上递推解决。

具体地，对于异或问题，求解对于 trie 树的某个子树 $p$，有大小为 $m$ 的背包，并且是否禁止删除子树中最小的数，答案是多少。将该问题表示为 $(p,m,0/1)$。

显然如果 $p$ 只有一个子树直接利用该子树的答案。否则考虑能否完全删除某一个子树，如果能则考察删除哪个子树更优，问题转化为 $(ls,m-sz_{rs},0/1)$ 和 $(rs,m-sz_{ls},0/1)$，其中 $sz$ 为子树内元素 $b_i$ 之和，$ls$ 和 $rs$ 为 trie 树上的左右儿子。

否则当前指向儿子的边对应位答案必然为零。所以枚举哪边为零然后整个背包都给它，取两边较大值，转化为 $(ls,m,0/1)$ 和 $(rs,m,0/1)$。

显然上下两种情况只会选择一个，所以每个子树至多只需要求解一个问题。可以在 $O(nk)$ 的时间复杂度进行递推得到。

对于加法问题也是类似。考虑 $(p,m,0/1)$，这里只有最后一位与之前不同，表示已经选择的高位是否顶这下界（类似数位 DP 中的做法）。同样的进行递推即可。因为有二分答案，这部分的复杂度是 $O(nk^2)$，不能通过。

考虑优化。注意到 trie 树一个结点在只有一个儿子的时候直接调用答案（并加上当前的那一位），所以可以将所有只有一个儿子的结点缩掉，于是现在整棵树只有 $2n-1$ 个结点，复杂度变为 $O(nk)$，可以通过。

代码细节较多，特别是在加法问题上，因为缩点边权将不止一位，需要考虑仔细考虑顶着下界时候的情况。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int Spp{1<<20};
char buf[Spp],*p1,*p2;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,Spp,stdin),p1==p2)?EOF:*p1++)
template <typename T>
void read(T &x) {
    char c;int f{1};
    do x=(c=getchar())^48;
    while (!isdigit(c)&&c!='-');
    if (x==29) x=0,f=-1;
    while (isdigit(c=getchar()))
        x=x*10+(c^48);
    x*=f;
}
template <typename T,typename ...Args>
void read(T &x,Args &...args) { read(x);read(args...); }
constexpr int N(1e5),M(4e5);
constexpr __int128 one{1};
pair<__int128,int> a[N+5];
__int128 lf[M+5],zf[M+5];
int L[M+5],R[M+5],ac[M+5],ls[M+5],rs[M+5],tot;
long long sz[M+5];
void init(int p,int l,int r,int dep) {
    L[p]=l;R[p]=r;
    sz[p]=ac[p]=lf[p]=zf[p]=0;
    while (dep>=0&&(a[l].first>>dep&1)==(a[r].first>>dep&1))
        zf[p]|=((a[l].first>>dep&1)<<dep),lf[p]|=((~a[l].first>>dep&1)<<dep),
            --dep;
    ac[p]=dep;
    if (dep==-1) {
        for (int i{l};i<=r;++i) sz[p]+=a[i].second;
        return;
    }
    int fr;
    for (int i{0};i<r-l+1;++i)
        if (a[l+i].first>>dep&1) {
            fr=l+i;
            break;
        } else if (~a[r-i].first>>dep&1) {
            fr=r-i+1;
            break;
        }
    init(ls[p]=++tot,l,fr-1,dep-1);
    init(rs[p]=++tot,fr,r,dep-1);
    sz[p]=sz[ls[p]]+sz[rs[p]];
}
__int128 ONE(int l,int r) {
    if (l<r) return 0;
    return ((one<<(l-r+1))-1)<<r;
}
__int128 solve1(int p,int m,bool ct,int dep) {
    if (ac[p]==-1) {
        return (one<<dep+1)-1;
    }
    if (ct) {
        if (sz[rs[p]]<=m) {
            return solve1(ls[p],m-sz[rs[p]],true,ac[p]-1)+(ONE(dep,ac[p]));
        } else {
            return max(solve1(ls[p],m,true,ac[p]-1),solve1(rs[p],m,false,ac[p]-1))+ONE(dep,ac[p]+1);
        }
    } else {
        __int128 ans{-1};
        if (sz[ls[p]]<=m) ans=max(ans,solve1(rs[p],m-sz[ls[p]],false,ac[p]-1));
        if (sz[rs[p]]<=m) ans=max(ans,solve1(ls[p],m-sz[rs[p]],false,ac[p]-1));
        if (ans!=-1) return ans+ONE(dep,ac[p]);
        else return max(solve1(ls[p],m,false,ac[p]-1),solve1(rs[p],m,false,ac[p]-1))+ONE(dep,ac[p]+1);
    }
}
__int128 limit;
int __lg(__int128 z) {
    if (z>>60) return __lg((long long)(z>>60))+60;
    else return __lg((long long)z);
}
__int128 solve2(int p,int m,bool limited,int dep) {
    if (ac[p]==-1) {
        if (limited) {
            auto z{lf[p]&(~limit)};
            if (!z) return ((limit&ONE(dep,ac[p]+1))|lf[p])^zf[p];
            else {
                z=__lg(z);
                return ((limit&ONE(dep,z+1))|lf[p])^(zf[p]);
            }
        } else return lf[p]^zf[p];
    }
    if (limited) {
        auto z{lf[p]&(~limit)};
        if (!z) {
            if (limit>>ac[p]&1) {
                auto prefix{(limit&ONE(dep,ac[p]+1))|lf[p]};
                prefix^=zf[p];
                __int128 ans{-1};
                if (sz[rs[p]]<=m) ans=max(ans,solve2(ls[p],m-sz[rs[p]],true,ac[p]-1));
                if (ans!=-1) return ans+prefix+ONE(ac[p],ac[p]);
                else return solve2(rs[p],m,true,ac[p]-1)+prefix;

            } else {
                auto prefix{(limit&ONE(dep,ac[p]+1))|lf[p]};
                prefix^=zf[p];
                __int128 ans{-1};
                if (sz[ls[p]]<=m) ans=max(ans,solve2(rs[p],m-sz[ls[p]],true,ac[p]-1));
                if (sz[rs[p]]<=m) ans=max(ans,solve2(ls[p],m-sz[rs[p]],false,ac[p]-1));
                if (ans!=-1) return ans+prefix+ONE(ac[p],ac[p]);
                else return max(solve2(ls[p],m,true,ac[p]-1),solve2(rs[p],m,false,ac[p]-1))+prefix;
            }
        } else {
            z=__lg(z);
            auto prefix{(limit&ONE(dep,z+1))|lf[p]};
            prefix^=zf[p];
            __int128 ans{-1};
            if (sz[ls[p]]<=m) ans=max(ans,solve2(rs[p],m-sz[ls[p]],false,ac[p]-1));
            if (sz[rs[p]]<=m) ans=max(ans,solve2(ls[p],m-sz[rs[p]],false,ac[p]-1));
            if (ans!=-1) return ans+prefix+ONE(ac[p],ac[p]);
            else return max(solve2(ls[p],m,false,ac[p]-1),solve2(rs[p],m,false,ac[p]-1))+prefix;
        }

    } else {
        __int128 ans{-1};
        if (sz[ls[p]]<=m) ans=max(ans,solve2(rs[p],m-sz[ls[p]],false,ac[p]-1));
        if (sz[rs[p]]<=m) ans=max(ans,solve2(ls[p],m-sz[rs[p]],false,ac[p]-1));
        if (ans!=-1) return ans+ONE(dep,ac[p]);
        else return max(solve2(ls[p],m,false,ac[p]-1),solve2(rs[p],m,false,ac[p]-1))+ONE(dep,ac[p]+1);
    }
}
void write(__int128 x){
	if(x < 0){putchar('-'); x = -x;}
	if(x > 9)write(x / 10);
	putchar(x % 10 + '0');
}
int main() {
    int c,T;read(c,T);
    while (T--) {
        int n,m,k;read(n,m,k);
        for (int i{1};i<=n;++i) read(a[i].first);
        for (int i{1};i<=n;++i) read(a[i].second);
        sort(a+1,a+1+n);tot=1;
        init(1,1,n,k-1);
        if (m>=sz[1]) {
            write(a[1].first+(one<<k)-1);
            putchar('\n');
            continue;
        }
        __int128 ans{solve1(1,m,true,k-1)};
        if (m>=a[1].second) {
            tot=1;
            init(1,2,n,k-1);
            __int128 L{a[1].first},R{(one<<k)-1};
            while (L<=R) {
                auto mid{L+R>>1};
                limit=mid-a[1].first;
                if (solve2(1,m-a[1].second,true,k-1)>=mid) {
                    ans=max(ans,mid);
                    L=mid+1;
                } else {
                    R=mid-1;
                }
            }
        }
        write(ans);
        putchar('\n');
    }
    return 0;
}
```
