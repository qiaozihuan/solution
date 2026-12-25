> **Upd 20241215:**
> 
> 在出题人[重造数据](https://www.luogu.com.cn/discuss/1021049)后，下文的根号分块做法[可以通过本题](https://www.luogu.com.cn/record/194660207)，完整代码在[这里](https://www.luogu.com.cn/paste/jhb2stlb)。
>
> 需要注意的是，此时空间不足以开下 $sum$ 数组，所以需要将所有询问离线，再同时枚举所有 $k$，这样一次只需要存一个块的信息。

对于众数，好像并没有什么好的维护方式，考虑分块：

假设分了 $tot$ 块，块长 $len_i$，通过维护 $sum_{i,j}$ 表示前 $i-1$ 块内 $j$ 出现的总次数，$mx_i$ 表示前 $i-1$ 块的众数，可以做到 $O(tot)$ 修改，$O(len_i)$ 查询块 $i$ 内的**所有**点的权值。

（具体的，第 $i$ 块内每个点的前缀众数要么是 $mx_i$，要么在块内出现过，枚举每个数统计次数即可计算。）

对于询问，由于 $\sum k$ 不大，可以直接枚举 $k$，每当 $n-k+1$ 进入了一个没有计算过的块，就用 $O(len_i)$ 的时间计算整个块。

假设 $las_k$ 表示查询 $k$ 时计算的最后一个块，由于这个块内的点计算了但不一定被用到，所以单次查询的复杂度为 $O(k+len_{las_k})$。

如果按照常见的分块方式，即按块长 $\sqrt n$ 分块，总的时间复杂度为 $O((n+m)\sqrt n+\sum k)$，我没卡过去，可能可以使用一些技巧卡过去。

这里使用一种类似倍增的分块方式，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/6978qgkv.png)

这样就可以保证 $len_{las_k}\le k$，单次查询的复杂度为 $O(k)$，单次修改复杂度为 $O(\log n)$，总时间复杂度为 $O((n+m)\log n+\sum k)$。

---

以下是主要部分代码（[提交记录](https://www.luogu.com.cn/record/194478747)，最大点在 400ms 左右）：

```cpp
const int N=3e5+10,M=20;
int n,m,a[N],b[N],tot,pos[N],L[M],R[M]; ll num[M][N],cnt[N],f[N];

pair<ll,int> mx[M]; vector<int> vc;

inline void chg(int x,int y){
    a[x]+=y;
    for(auto p:vc)
        if(x<p){
            num[pos[p]][b[x]]+=y;
            mx[pos[p]]=max(mx[pos[p]],make_pair(num[pos[p]][b[x]],b[x]));
        }
}

inline void calc(int p){
    pair<ll,int> now=mx[p];
    for(int i=L[p];i<=R[p];++i){
        cnt[b[i]]+=a[i];
        now=max(now,make_pair(cnt[b[i]]+num[p][b[i]],b[i])),f[i]=(ll)now.second*a[i];
    }
    for(int i=L[p];i<=R[p];++i) cnt[b[i]]=0;
}

inline int que(ll x){
    for(int k=1;k<=n;++k){
        if(pos[n-k+1]!=pos[n-k+2]) calc(pos[n-k+1]);
        x^=f[n-k+1];
        if(!x) return k;
    }
    return -1;
}

inline void solve(){
    read(),n=read(),m=read();
    for(int i=1;i<=n;++i) a[i]=read(),b[i]=read();
    for(int i=1;(1<<i)<=n;++i) pos[n-(1<<i)+1]=1;
    pos[1]=1;
    for(int i=1;i<=n;++i){
        pos[i]+=pos[i-1];
        if(pos[i]!=pos[i-1]) R[pos[i-1]]=i-1,L[pos[i]]=i;
    }
    tot=pos[n],R[pos[n]]=n;
    for(int i=1;i<=n;++i){
        if(i==L[pos[i]]){
            memcpy(num[pos[i]],cnt,sizeof cnt);
            for(int j=1;j<=n;++j) mx[pos[i]]=max(mx[pos[i]],make_pair(cnt[j],j));
            vc.emplace_back(i);
        }
        cnt[b[i]]+=a[i];
    }
    memset(cnt,0,sizeof cnt);
    for(int op,x,y;m;--m){
        op=read();
        if(op==1) x=read(),y=read(),chg(x,y); else printf("%d\n",que(read()));
    }
}
```
