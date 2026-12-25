~~第一步：读对题。不要像某些人一样读成非空做了大半天。~~

设 $|T|=m$。

首先因为每个前缀可以为空，所以具有单调性，这个结构还是很不错的。于是我们的主体思路就是对于每个 $(l,k)$，求出最大的 $r$ 满足 $(l,r,k)$ 合法，再对答案进行贡献。

找到最大的 $r$ 是容易的，每次跳最长的前缀就行了。我们设 $nxt_i$ 表示最大的 $j$ 满足 $[i,j]$ 是一个给定 $S$ 的前缀，容易二分 + 哈希预处理。那么我们每次就是跳 $[l,i]$ 中 $nxt$ 最大的，这样跳 $k$ 次。时间复杂度 $\mathcal O(mK)$。

考虑优化。这样的向后跳的结构启发我们倍增优化，但是由于每次要进行一个跟 $l$ 有关的 RMQ，看起来并不好处理。发现我们每次跳到 $nxt_i$ 之后，$[l,i]$ 的 $nxt$ 不会成为下一次的最大值，因此每一步只和上一步相关了。

我们可以建树，记 $pos_i$ 表示 $[i,nxt_i+1]$ 中 $nxt$ 最大的下标，那么 $i$ 向 $pos_i$ 连边。这形成了一个森林（根节点有一个自环），那么我们跳 $k$ 次的过程实际上相当于在这棵树上跳 $k-1$ 次祖先，途中经过的 $k$ 个点（可能重复）对应的 $nxt$ 作为 $k$ 个区间的右端点。

那么这就可以倍增了。先考虑第一问，我们可以设 $f_{i,j}$ 表示从 $i$ 开始跳 $2^j$ 步到哪里，$g_{i,j}$ 表示从 $i$ 开始跳 $2^j$ 步的 $nxt$ 之和，这样就能算答案了。

第二问也是类似的，我们需要给过程中所有点进行若干次区间加等差数列，可以用树上差分维护二阶差分的标记次数，要分类讨论每个点深度是否 $\ge K$（如果 $<K$ 会在自环上跳，要特殊处理）。总时间复杂度 $\mathcal O(nm+m\log m)$。

代码实现的是 $\mathcal O(nm\log m)$ 的，实际上二分哈希的查询容易优化到 $\mathcal O(1)$。

好像写丑了，大家看一乐吧。

```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
#define pii pair<ll,ll>
#define rep(i,a,b) for(ll i=(a);i<=(b);++i)
#define per(i,a,b) for(ll i=(a);i>=(b);--i)
using namespace std;
bool Mbe;
ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
void write(ll x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
const ll N=5e5+9,B=3147;
ll typ,n,K,m,nxt[N],len[11];
ll rg[N],st[20][N],lg[N],dep[N];
ll go[N],up[20][N],sum[20][N];
ll tag[N],tag2[N],s1[N],s2[N],tag3[N],tag4[N],tag5[N],tag6[N];
char s[11][50009],t[N];
ull preh[11][50009],pw[N],th[N];
vector<ll>to[N];
ull Ht(ll l,ll r){
    return th[r]-th[l-1]*pw[r-l+1];
}
ll Query(ll l,ll r){
    r=min(r,m);
    ll p=lg[r-l+1];
    if(rg[st[p][l]]>rg[st[p][r-(1<<p)+1]])return st[p][l];
    return st[p][r-(1<<p)+1];
}
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    typ=read(),n=read(),K=read();
    rep(i,1,n)scanf("%s",s[i]+1),len[i]=strlen(s[i]+1);
    scanf("%s",t+1),m=strlen(t+1);
    rep(i,1,n){
        rep(j,1,len[i])preh[i][j]=preh[i][j-1]*B+s[i][j];
    }
    pw[0]=1;
    rep(i,1,m)pw[i]=pw[i-1]*B,th[i]=th[i-1]*B+t[i];
    rep(i,1,m){
        ll l=i,r=m,pos=i-1;
        while(l<=r){
            ll mid=(l+r)>>1;
            ull H=Ht(i,mid);
            bool fl=0;
            rep(j,1,n){
                if(mid-i+1<=len[j]&&preh[j][mid-i+1]==H){
                    fl=1;
                    break;
                }
            }
            if(fl)pos=mid,l=mid+1;
            else r=mid-1;
        }
        rg[i]=pos;
    }
    rep(i,1,m)st[0][i]=i;
    rep(i,2,m)lg[i]=lg[i>>1]+1;
    rep(k,1,lg[m]){
        rep(i,1,m-(1<<k)+1){
            if(rg[st[k-1][i]]>rg[st[k-1][i+(1<<(k-1))]])st[k][i]=st[k-1][i];
            else st[k][i]=st[k-1][i+(1<<(k-1))];
        }
    }
    rep(i,1,m)go[i]=Query(i,rg[i]+1);
    per(i,m,1)dep[i]=dep[go[i]]+1;
    rep(i,1,m)up[0][i]=go[i],sum[0][i]=rg[i];
    rep(k,1,19){
        rep(i,1,m){
            up[k][i]=up[k-1][up[k-1][i]];
            sum[k][i]=sum[k-1][up[k-1][i]]+sum[k-1][i];
        }
    }
    ll ans=0;
    rep(i,1,m){
        ll u=i,sm=0;
        per(k,19,0){
            if((K>>k)&1)sm+=sum[k][u],u=up[k][u];
        }
        if(dep[i]>K){
            tag[i]++,tag[u]--;
            tag4[i]-=i-2,tag4[u]+=i-2;
            tag5[i]--,tag5[u]++;
            tag6[i]+=i-1,tag6[u]-=i-1;
            tag3[i]+=i-2,tag3[u]-=i-2;
            tag2[i]--,tag2[u]++;
        }
        else {
            tag[i]++,tag[u]+=(K-dep[i]);
            tag4[i]-=i-2,tag4[u]-=(K-dep[i])*(i-2);
            tag5[i]--,tag5[u]-=(K-dep[i]);
            tag6[i]+=i-1,tag6[u]+=(K-dep[i])*(i-1);
            tag3[i]+=i-2,tag3[u]+=(K-dep[i])*(i-2);
            tag2[i]--,tag2[u]-=(K-dep[i]);
        }
        ll sumlen=sm-K*(i-1);
        ans+=sumlen;
        s1[i]+=sumlen+K,s2[i]-=K;
    }
    write(ans),putchar('\n');
    rep(i,1,m){
        if(go[i]^i){
            tag[go[i]]+=tag[i];
            tag2[go[i]]+=tag2[i];
            tag3[go[i]]+=tag3[i];
            tag4[go[i]]+=tag4[i];
            tag5[go[i]]+=tag5[i];
            tag6[go[i]]+=tag6[i];
        }
    }
    rep(i,1,m){
        s2[rg[i]+1]+=rg[i]*tag[i]+tag4[i];
        s2[rg[i]+2]+=rg[i]*tag5[i]+tag6[i];
        s1[rg[i]+1]+=rg[i]*tag2[i]+tag3[i];
    }
    rep(i,1,m)s2[i]+=s2[i-1];
    rep(i,1,m)s1[i]+=s1[i-1],s2[i]+=s2[i-1];
    rep(i,1,m)write(s1[i]+s2[i]),putchar(' ');
    cerr<<"\n"<<clock()*1.0/CLOCKS_PER_SEC*1000<<"ms\n";
    return 0;
}
```
