[题目传送门](https://www.luogu.com.cn/problem/P5043)

看到树的同构，很容易想到 Hash。本题是无根树，我们先考虑有根树怎么做。

### 1. 有根树的同构
判断有根树是否同构时，可以把这些树 Hash 一下。两棵有根树同构，仅当它们的 Hash 值相同，在 Hash 值相同的情况下，也可能有极小的概率两棵树不同构。但如果 Hash 值不同，那么它们不可能同构。

可以写多值 Hash 来降低冲突的概率，但是本题不卡。

对于树的 Hash 值的设计比较随意，可以设以结点 $x$ 为根的子树的 Hash 值为以 $x$ 的子结点为子树 Hash 值的异或和与质数 $P$ 的乘积，同时也可以在转移 Hash 值时加一些位运算等来降低冲突概率。

### 2. 无根树的同构
现在再回到题目考虑无根树。注意到一棵无根树最多有两个重心，只需把以重心为根时的 Hash 值求出来即可。我们可以用 `map` 维护同构树的最小编号，对于第 $i$ 棵树，先用 DFS 求出它的重心，对它的每个重心进行 Hash，如果 Hash 值在 `map` 中存在，那么答案就是 `map` 中的对应值；否则若不存在就加入 `map`，答案就是 $i$。

除去 `STL` 的查询，时间复杂度为 $O(mn)$，轻松过本题。

### 代码实现
**Code：** （C++11）
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ULL;
const int MAXN=2E02,P=139;
int m,n,fa,ans;
map<pair<ULL,ULL>,int> id;
set<int> tree[MAXN+5];
unsigned long size[MAXN+5],w[MAXN+5];
set<int> centre;
void getCentre(int x,int fa) {
  size[x]=1;
  for(auto it=tree[x].begin();it!=tree[x].end();it=next(it)) {
    int y=* it;
    if(y==fa)  continue;
    getCentre(y,x);
    size[x]+=size[y];
    if(size[y]>w[x])  w[x]=size[y];
  }
  if(w[x]<=n/2 && n-size[x]<=n/2)
    centre.insert(x);
}
ULL Hash(int x,int fa) {
  ULL res=0;
  size[x]=1;
  for(auto it=tree[x].begin();it!=tree[x].end();it=next(it))
    if(* it!=fa) {
      ULL h=Hash(* it,x);
      res=res^h^(h<<17);
      size[x]+=size[* it];
	}
  (res*=P)+=size[x];
  return res;
}
int main() {
  scanf("%d",&m);
  for(int i=1;i<=m;i++) {
    memset(size,0,sizeof size);
    memset(w,0,sizeof w);
    centre.clear();
    scanf("%d",&n);
    for(int j=1;j<=n;j++)
      tree[j].clear();
    for(int j=1;j<=n;j++) {
      scanf("%d",&fa);
      if(fa) {
        tree[fa].insert(j);
        tree[j].insert(fa);
	  }
	}
	getCentre(1,0);
	ans=i;
	pair<ULL,ULL> h;
	for(auto it=centre.begin();it!=centre.end();it=next(it))
	  if(it==centre.begin())
	    h.first=Hash(* it,0);
	  else
	    h.second=Hash(* it,0);
	if(centre.size()>1) {
	  if(h.first>h.second)
	    swap(h.first,h.second);
	}
	else
	  h.second=h.first;
	if(id.count(h)==0)
	  id[h]=i;
	printf("%d\n",id[h]);
  }
}

```
