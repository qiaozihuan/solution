注：我们称把 $i$ 加入 $S$ 为把 $i$ skip 掉。称 $X$ 为原题中的 $x$。

显然把这个东西放到 trie 上。

那么有一种很常见的思路，就是让答案尽量满足高位是 $1$。

显然 $\forall x$ 有 $x \operatorname{xor} k\le x+k$。

那么考虑我们现在递归到 trie 上一个节点，左子树与右子树都不为空。那么三种可能：

- skip 左子树所有数，$Ans$ 这位为 $1$，$X$ 这位为 $0$；
- skip 右子树所有数，$Ans$ 这位为 $1$，$X$ 这位为 $1$；
- 都不 skip 直接递归下去求解，$Ans$ 这位为 $0$, $X$ 这位为**递归下去的方向**。

显然能使答案为 $1$ 就为 $1$。因此每个子树只会被递归一次。

那么如何判断能不能 skip？

令 $w$ 为被 skip 的最小值，判断更新 之后会不会导致 $Ans>w+X$。如果会导致就不能 (因为高位已经确定的大小关系不会因为低位而改变）。

同时需要注意到 $b_i$ 的限制，这个只要记录还剩下多少体力值可用就好了。

上面提到每个子树只会被递归一次，所以直接搜一遍完事，搜的时候传一下当前节点的 $Ans,X,w$ 和剩余体力值。

时间复杂度 $O(n\log V)$，$V$ 为值域。

考场代码，勿喷。

---

但凡多给我半个小时……

``` cpp
#include<bits/stdc++.h>
#define ll __int128
const ll zzp=1;
const ll inf=(zzp<<122);
using namespace std;

ll read(){
    ll n; char c;
    while (!isdigit(c=getchar())) ; n=c-'0';
    while (isdigit(c=getchar())) n=n*10+c-'0';
    return n;
}

void write(ll x){
    if (x>=10) write(x/10);
    putchar(x%10+'0');
    return ;
}
void writeln(ll x){write(x); putchar('\n'); return;}

int n, m, k;
ll a[100005],b[100005];

int ch[12000007][2], tot;
ll mn[12000007], w[12000007];
void add(ll x,ll w_){
    int u=1;
    for (int i=k-1;i>=0;i--){
        mn[u]=min(mn[u],x); w[u]+=w_;
        int v=((x>>i)&1);
        if (!ch[u][v]){
            ch[u][v]=++tot;
            mn[tot]=inf; w[tot]=0;
            ch[tot][0]=ch[tot][1]=0;
        }
        u=ch[u][v];
    }
    mn[u]=x; w[u]+=w_;
}

void Init(){
    tot=1; 
    mn[1]=inf; w[1]=0;
    ch[1][0]=ch[1][1]=0;
    mn[0]=inf; w[0]=0;
}

ll dfs(int u,ll low,ll now,int dep, int tag,ll cur,ll tmp){
    // if (low>(zzp<<dep+1)) return -inf;
    // printf("%lld %d %d %d %d %d>\n",low,u,dep,ch[u][0],ch[u][1],tag);
    if (dep<0) return 0;
    if (!u) return (zzp<<dep+1)-1-max((ll)(0),tag?low:0);
    ll res=0;

    // if (low<(zzp<<dep)||!tag){
    //     if ((low<0||!tag)&&!(!tag&&!mn[ch[u][0]])&&now>=w[ch[u][0]]){
    //         if (!tag){
    //             res=max(res,(zzp<<dep)+dfs(ch[u][1],(zzp<<dep)-mn[ch[u][0]],now-w[ch[u][0]],dep-1, 1));
    //         }else res=max(res,(zzp<<dep)+dfs(ch[u][1],low+(zzp<<dep),now-w[ch[u][0]],dep-1, 1));
    //     }else res=max(res,dfs(ch[u][0],low,now,dep-1,tag));
    // }
    // if (1){
    //     if ((low<(zzp<<dep)||!tag)&&now>=w[ch[u][1]]){
    //         res=max(res,(zzp<<dep)+dfs(ch[u][0],low,now-w[ch[u][1]],dep-1,tag));
    //     }else res=max(res,dfs(ch[u][1],low-(zzp<<dep),now,dep-1,tag));
    // }
    bool ioi=1;
    if (now>=w[ch[u][0]]&&(low<0||!tag)&&!(!tag&&(cur<<dep+1)>=mn[ch[u][0]]+(tmp<<dep+1))){
        if (!tag&&ch[u][0]) res=max(res,(zzp<<dep)+dfs(ch[u][1],(cur*2+1<<dep)-(tmp<<dep+1)-mn[ch[u][0]],now-w[ch[u][0]],dep-1, 1, (cur<<1)+1, tmp<<1));
        else res=max(res,(zzp<<dep)+dfs(ch[u][1],low+(zzp<<dep),now-w[ch[u][0]],dep-1, tag, (cur<<1)+1, tmp<<1));
        ioi=0;
    }else res=max(res,dfs(ch[u][1],low-(zzp<<dep),now,dep-1,tag,cur<<1, (tmp<<1)+1));
    if (now>=w[ch[u][1]]&&(low<(zzp<<dep)||!tag))
        res=max(res,(zzp<<dep)+dfs(ch[u][0],low,now-w[ch[u][1]],dep-1,tag,cur*2+1, tmp*2+1));
    else if ((low<(zzp<<dep)||!tag)&&ioi) res=max(res,dfs(ch[u][0],low,now,dep-1,tag,cur*2, tmp*2));
    return res;
}

void Solve(){
    Init();
    scanf("%d %d %d",&n,&m,&k);
    for (int i=1;i<=n;i++) a[i]=read();
    for (int i=1;i<=n;i++) b[i]=read();
    for (int i=1;i<=n;i++) add(a[i],b[i]);
    if (w[1]<=m){
        ll ans=(zzp<<k);
        for (int i=1;i<=n;i++) ans=min(ans,a[i]);
        return writeln(ans+(zzp<<k)-1);
    }
    writeln(dfs(1,0,m,k-1,0,0,0));
    return;
}


int main(){
    // freopen("test.in","r",stdin);
//    freopen("1.in","r",stdin);
//    freopen("xor.out","w",stdout);
    int c,t; scanf("%d %d",&c,&t);
    while (t--) Solve();
}
```
