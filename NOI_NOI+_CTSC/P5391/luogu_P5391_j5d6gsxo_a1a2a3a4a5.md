# BFS ~~卡卡~~ 剪枝滚动数组
## 思路
不滚动数组的 01 背包可以 $O(qV)​$ 做，但是空间复杂度炸了，所以考虑优化空间。

可以离线处理，思考每个答案所需要的序列：在前一个未删除的数的序列后加一个数，可以抽象成图论连边，最后发现连成一颗树，每个节点的序列为到根节点路径上的数，那么可以跑树形 DP。

请循其本——如何优化空间？离线到在树上从根节点开始跑，在当前节点时，大胆猜测当前节点向上的路径的数组已经没啥用了，这样就可以滚掉上面的数组，发现仅需要保证当前节点向上的路径把旁生节点全更新完了就行，那么~~树链~~ BFS 就满足了这个条件，所以写 BFS + 背包，然后剪枝滚动数组就过了。

## 细节
- 如果到新一层那么就需要把上一层的数组滚掉。
- 如果该节点没有儿子，那么可以统计完答案直接在当前层滚掉该数组。
- 当前数组跑背包时，由于是完全背包，所以可以被当前更新的数组更新。
- 删除操作输出可以直接建一个向上上个点连边的节点。

```cpp
#include<bits/stdc++.h>
using namespace std;
short q,m,zhan[20001],cnt,w[20001],jia[20001],shen[20001],dy[20001],laody[20001],fa[20001];
int da[20001];
vector<short> dian[20001];
vector<int> f[20001],lao[20001];
string sr;
queue<short> dui;
int main()
{
	cin>>q>>m;
	int cab=0;
	for(int i=1,o1,o2;i<=q;i++)
	{
		cin>>sr;
		if(sr=="add")
			cin>>w[++cnt]>>jia[cnt],
			dian[zhan[cab]].push_back(cnt),
			fa[cnt]=zhan[cab],zhan[++cab]=cnt;
		else
		{
			cab=(cab-1<0)?0:cab-1;
			cnt++,dian[zhan[cab]].push_back(cnt);
			fa[cnt]=zhan[cab];
		}
	}
	dui.push(0);
	cab=0;
	int shang=0,zui=0;
	for(int j=0;j<=m;j++) f[0].push_back(0),lao[0].push_back(0); 
	while(!dui.empty())
	{
		int x=dui.front(),chang=dian[x].size();dui.pop();
		if(shang!=shen[x])//到了新一层，给上一层滚一下 。 
		{
			for(int i=0;i<=q;i++) laody[i]=dy[i],dy[i]=0;
			for(int i=0;i<=cab;i++) for(int j=0;j<=m;j++) lao[i][j]=f[i][j],f[i][j]=0;
			shang=shen[x],cab=0;
		}
		cab++;
		if(zui<cab)
		{
			for(int j=0;j<=m;j++) f[cab].push_back(0),lao[cab].push_back(0);//动态数组开空间 。 
			zui=cab;
		}
		dy[x]=cab;
		for(int j=0;j<=m;j++) f[cab][j]=lao[laody[fa[x]]][j];
		for(int j=w[x];j<=m;j++)
			f[cab][j]=max(f[cab][j],lao[laody[fa[x]]][j-w[x]]+jia[x]),
			f[cab][j]=max(f[cab][j],f[cab][j-w[x]]+jia[x]);//完全背包特性。 
		for(int j=0;j<=m;j++) da[x]=max(da[x],f[cab][j]);
		if(chang==0) cab--;//当前层直接滚掉没用的节点 。 
		for(int i=0;i<chang;i++)
		{
			int v=dian[x][i];
			dui.push(v);
			shen[v]=shen[x]+1;
		}
	}
	for(int i=1;i<=q;i++) cout<<da[i]<<'\n';
	return 0;
}
```
