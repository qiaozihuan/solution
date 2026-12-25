以下 Cherry 称为 A，Chocolate 称为 B。

假设 A 当前选的第一个点是 $u$，删掉 $u$ 后整棵树会分成若干棵子树 $T_1,T_2,\cdots,T_d$。B 选择的棕色点一定在某棵子树 $T$ 中。则目前能对得分有贡献的点一共有 $n-|T|$ 个。假设 B 在 $T$ 中选择了点 $v$，删掉 $v$ 后 $T$ 这坨子树又会分裂成一堆子树，而 A 一定会选择最大的那棵子树。因此 B 会让最大子树尽量小，也就是选择重心。设重子树大小为 $w_v$，则棕色点为 $v$ 时得分为 $n-|T|+w_v$。

那么固定第一个点 $u$ 的答案就是 $\min \limits _{T} (n-|T|+ \min \limits _{v \in T} w_v)$。

那么枚举第一个点肯定 T 飞。考虑如何优化。

考虑先乱选一个点 $u$，选完一个点后遍历所有子树，选出一棵 B 选的分数最小化的子树。那么 B 会选择 $|T|-\min \limits _{v \in T} w_v$ 最大的子树。由于如果第一个点选其他子树中的点一定不优，所以只要递归这棵子树继续选点。

每次选择重心进行一个类似于点分治（但又有点不像）的过程即可做到 $O(n \log n)$。

:::info[关于“选其他子树一定不优”结论的证明]
方便起见，设 $c(T)=\min \limits _{v \in T} w_v,f(T)=|T|-c(T)$，$P$ 为使 $n-|T|+ c(T)$ 取到最小的子树。显然，$f$ 越大对 B 越有利，对 A 越不利。

设当前的根（第一个粉点）是 $u$，目前候选的粉点 $x$ 不在 $P$ 内，在 $Q$ 内。如果第一个点选 $x$，B 可以把棕色点放在去掉 $x$ 后包含 $u$ 的子树内。设这个子树为 $R$，大概是这样。

![](https://cdn.luogu.com.cn/upload/image_hosting/aowickct.png)

我们发现 $P \subseteq R$。所以 $|P| \leq |R|$。令 $\Delta =|R|-|P|$。所以 $c(R) \leq c(P) + \Delta$。

得到 $f(P)=|P|-c(P)$，$f(R)=|R|-c(R)\geq (|P|+\Delta)-(c(P)+\Delta)=|P|-c(P)=f(P)$。所以 $f(R) \geq f(P)$。

所以选任意其他点都不可能比 $u$ 更优。

~~感觉讲了一堆废话。~~
:::

:::info[代码]
```cpp
#include <bits/stdc++.h>

//#define int long long

#define fr for

using namespace std;

inline int read(){
	int x=0,f=0;char ch=getchar();
	while(ch<'0'||ch>'9'){
		f|=ch=='-';ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return f?-x:x;
}
const int N=100007;
int vis[N],s[N],w[N];
int ct,n,maxp;int cnt;int ans;
vector<int>G[N],lis[N];
void C(int u,int f){
	s[u]=1;w[u]=0;
	for(auto p:G[u]){
		if(p==f||vis[p])	continue;
		C(p,u);
		s[u]+=s[p];
		w[u]=max(w[u],s[p]);
	}
	w[u]=max(w[u],cnt-s[u]);
	maxp=min(maxp,w[u]);
}
void S(int u,int fa,int rt){
  s[u]=1;w[u]=0;
  lis[rt].push_back(u);
  fr(auto v:G[u]){
    if(v==fa)continue;
    S(v,u,rt);
    s[u]+=s[v];w[u]=max(w[u],s[v]);
  }
}

void D(int u){if(!cnt)return;
  maxp=11451419;
  C(u,0);
  ct=0;
  fr(int i=1;i<=n;i++){
    if((!vis[i])&&w[i]==maxp){
      ct=i;break;
    }
  }cnt--;
  vis[ct]=1;
  // if(!cnt)return;
  int res=n,pos=ct;
  fr(auto v:G[ct]){
    lis[v].clear();
    S(v,ct,v);
    int nxt=v;
//    C(v,ct);
  fr(auto p:lis[v]){
    w[p]=max(w[p],s[v]-s[p]);
    
  }
    fr(auto p:lis[v]){
      if(w[p]<w[nxt])nxt=p;
    }
    int cur=n-s[v]+w[nxt];
    if(cur<res){
      res=cur;pos=v;
    }
  }
  ans=max(ans,res);
  fr(auto v:G[ct]){
    if(v==pos)continue;
    fr(auto p:lis[v]){
      if(!vis[p]){
        vis[p]=1;cnt--;
      }
    }
  }
  if(cnt&&(!vis[pos]))D(pos);
}
signed main(){
  n=read();cnt=n;maxp=1145141;
  fr(int i=1;i<n;i++){
    int u=read(),v=read();G[u].push_back(v);G[v].push_back(u);
  }
  D(1);
  printf("%d\n",ans);
  return 0;
}

```

:::
