## 题面解释：
$1\sim n$ 的点对应 $1\sim n$ 的点权，已知部分点权，要求子节点点权小于父节点，确定所有能确定的点权。
## 思路分析：
对于未知点权的点，我们处理出每个节点最大能取的点权 $mx_i$，然后从小到大排序。双指针枚举点权和点，若枚举到这个点的 $mx_i$ 恰为当前点权，把其加入点集中。每次枚举到未被确定的点权则加入点权集中。

现在变成了两个集合互相映射，能一一对应的充要条件是大小相同。所以一旦两个集合大小相同，这写点和点权就可以消去。特别的，若此时集合恰有一个元素，这个元素被确定了。

然后我自信写代码：`mx[u]=(z[u]?z[u]:mx[fa[u]]-1);`，然后 `WA` 成 $33$ 分。我初步思索无果后，尝试多轮确定（即将一样的流程多次运行），发现并没有什么功效。那么就可以说明一个问题：我的 $mx_i$ 卡的不够死！

然后我们发现，如果当前的 $mx_i$ 已经被别的节点确定了，当前的 $mx_i$ 就可以更小，这里很容易想到用一个并查集维护。若当前节点未确定指向自身，已确定指向 $i-1$。

恭喜你成功想出了此题正解!!!
## AC Code:
很难想象这么明确的思路到我手上成了这样一坨的代码，将就看吧，不喜轻喷。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+10;
int n,fa[N],z[N],mx[N],id[N],f[N];
bool bk[N];vector<int>g[N];
int find(int x){return(x==f[x]?x:f[x]=find(f[x]));}
void dfs(int u){
	if(z[u])mx[u]=z[u];
	else mx[u]=find(mx[fa[u]]-1);
	for(int v:g[u])
		if(v!=u)dfs(v);
}
inline bool cmp(int x,int y){
	return mx[x]<mx[y];
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++)f[i]=i;
    for(int i=1;i<=n;i++){
		cin>>fa[i]>>z[i];
		g[fa[i]].push_back(i);
		if(z[i])mx[i]=z[i],bk[z[i]]=1,f[z[i]]=z[i]-1;
		else if(i==fa[i])z[i]=n,bk[n]=1;
	}
	for(int i=1;i<=n;i++)if(i==fa[i])dfs(i);
	for(int i=1;i<=n;i++)id[i]=i;
	sort(id+1,id+n+1,cmp);
	for(int i=1,j=1,s,p=0,q=0;i<=n&&j<=n;j++){
		while(j<=n&&bk[j])j++;q++;
		while(i<=n&&mx[id[i]]<=j){
			if(!z[id[i]])s=id[i],p++;i++;
		}if(p==q){if(p==1)z[s]=j;p=q=0;}
	}
	for(int i=1;i<=n;i++)
		cout<<z[i]<<'\n';
	return 0;
}
```
