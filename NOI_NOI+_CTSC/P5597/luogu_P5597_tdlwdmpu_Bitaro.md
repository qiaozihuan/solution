观察可得复读序列具有以下性质：

> 每次复读终点距离起点相对位置不变

这很好证，因为每次我们都能执行完复读序列，所以最终走到的地方距离起点相对位置肯定一样。

我们首先尝试构建一个合法的复读序列，使其能遍历整棵树。

这个复读序列需要满足以下条件：

1. 从根开始，执行复读序列后终点不能为根。否则复读序列不能向下走（这里我们忽略遍历整棵树后回到根的情况，因为这肯定不优）。

2. 从当前点走到复读终点的所有节点，如果其有两个儿子，其另一个儿子及其子树必须在复读序列中被遍历过。因为根据条件一，我们不会走回头路。

对于条件二，我们有疑问：为什么我们不能在中途向上走走到起点的父亲处，然后将其子树里未遍历的节点遍历呢？因为我们会在根节点执行一次复读序列，而根节点处是不能向上走的。

然后我们发现，为了满足条件二，我们实际上遍历序列是一棵子树，其形态为每次经过的必经点的并。下图是一个例子，其中规定从根开始终点为 $2$，不同颜色代表着每一次复读对应的子树。

![](https://cdn.luogu.com.cn/upload/image_hosting/ffguow5t.png)

我们尝试计算这颗树的对应遍历序列的长度。显然这个长度只与我们提取出的子树有关。如果子树大小为 $tot$，那么我们除了到终点那一条长度为 $len$ 的链，其他边都要经过两次（去一次，回来一次）。于是为 $2\times (tot-1)-len$。

既然复读序列只与终点有关，我们当然可以枚举终点，然后 $O(n)$ 处理整棵树。时间复杂度为 $O(n^2)$，可以通过此题。

```cpp
/*
slow is fast
*/
#include<bits/stdc++.h>
#define pre(i,a,b) for(int i=a;i<=b;++i)
#define suf(i,a,b) for(int i=a;i>=b;--i)
#define ll long long
#define pii pair<int,int>
using namespace std;
const int N=1e5+6,p=1e9+7;
namespace Y {
string str,tmp;
int n,a[N][2],fa[N],s[N][2],sz[N],now[N],tr[N][2];
int tot=0;
void huo(int u,int &w,int fin) {
  if(w==0) w=++tot;
  if(u==fin) return ;
  if(s[u][0]) huo(s[u][0],tr[w][0],fin);
  if(s[u][1]) huo(s[u][1],tr[w][1],fin);
}
void MAIN() {
  cin>>str;
  n=str.size();
  int u=1,cnt=1;
  pre(i,0,n-1) {
    if(str[i]=='0') {
      u=fa[u];
      while(now[u]==sz[u]-1) {
        now[u]++;
        u=fa[u];
      };
      if(i!=n-1) assert(s[u][1]);
      now[u]++;
      u=s[u][1];
    } else if(str[i]=='1') {
      sz[u]=1;
      s[u][0]=++cnt;
      fa[cnt]=u;
      u=s[u][0];
    } else if(str[i]=='2') {
      sz[u]=1;
      s[u][1]=++cnt;
      fa[cnt]=u;
      u=s[u][1];
    } else {
      sz[u]=2;
      s[u][0]=++cnt;
      fa[cnt]=u;
      s[u][1]=++cnt;
      fa[cnt]=u;
      u=s[u][0];
    }
  }
  int ans=2e9;
  pre(i,2,n) {
    int u=i,cnt=0,fin;
    memset(tr,0,sizeof tr);
    tot=0;
    vector<int> tmp;
    while(u!=1) {
      if(s[fa[u]][0]==u) tmp.push_back(0);
      else tmp.push_back(1);
      u=fa[u],++cnt;
    }
    reverse(tmp.begin(),tmp.end());
    u=fin=1;
    int rt=0;
    while(u) {
      fin=u;
      for(auto to:tmp) fin=s[fin][to];
      huo(u,rt,fin);
      u=fin;
    }
    int now=((tot-1)*2)-tmp.size();
    ans=min(ans,now);
  }
  cout<<ans<<endl;
}
};//namespace Y
signed main() {
  auto I=freopen("text.in","r",stdin);
  auto O=freopen("text.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int T=1;
	while(T--) Y::MAIN();
	return 0;
}
```
