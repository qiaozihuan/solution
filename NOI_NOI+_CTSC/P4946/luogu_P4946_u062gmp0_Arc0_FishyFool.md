:::info[观前提示]
本题解将介绍一种用偏门知识点降维打击的做法，故对前置知识有一定要求。
:::

# 前置知识

- 广义串并联图（建议去有标签的题目自行了解）
- 初中物理电学知识

# 分析

电阻最简单的关系就是串联和并联，而这题又保证电路最复杂也是并联套串联，所以不难想到广义串并联图。\
事实上，这题的图可以更复杂一点，像是说明提示的图 B 也是可以用广义串并联图借过的。当然题目描述里那两种还是不能做。

# 详细做法

我们考虑用广义串并联图将原电路缩成电源边和所有电阻的等价电阻所在边构成的二元环。\
预处理时，我们不存入电源边，改为记录全局电压，并且使端点度数加 $2$。这样就保证了电源边不会干扰后面的缩图且电源端点不会被缩掉。\
然后读入电阻边时，我们记下连接端点 $u$，$v$ 的边的序号。如果读入的电阻边端点已经相连且仅由一条边相连，我们像后文处理并联一样并掉这对重边并新建边连接端点。设相互并联的两条边序号为 $i$，$j$，则新边电阻为：
$$\frac{R_iR_j}{R_i+R_j}$$
存完图后，我们跑一遍广义串并联图缩图，其算法和**拓扑排序**高度相似：这题原图是回路且电源两端度数做了特殊处理，所以不会缩一度点，我们每次找到度数为 $2$ 的点，删去两端的边 $i$，$j$ 并给这个点两边的点连一条新边，阻值为：
$$R_i+R_j$$
然后如果两边的点形成了简单的并联，按预处理中处理重边的方法去掉它们。如果处理了并联，还要检查处理后的端点度数是否为 $2$，是则加入队列。\
那么说了半天，我们该如何测量原电路的各处电流呢？\
我们注意到，上述缩掉串联和并联的操作中，都是两条边缩成一条边。换句话说，在整个缩图过程（包括预处理删重边），我们对于每个边建立节点，形成一棵二叉树，每个非叶子节点的儿子都是缩成自己的两条边，并给节点标记说明是缩串联得到还是缩并联得到。缩完后我们将电源电压丢给树的根节点，算出电流（也是电源所在边的电流），随后进行搜索，根据电压的分配规律往下推，最后叶子节点的电压即对应原图每条边的电压。最后对根节点和所有叶子节点代表的边的电流取最值，得到答案。\
搜索过程中，对于节点 $u$ 的左儿子 $l$ 和右儿子 $r$，若 $u$ 由缩串联得到：
$$U_l=U_u\times\frac{R_l}{R_u}$$
$$U_r=U_u-U_l$$
否则由缩并联得到：
$$U_l=U_r=U_u$$

# 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
int n,m,cnt,d[229028],pos,Pos,rt;
double U,Imx,Imn,R[229028];
struct node{
	int tag;
	double u,I;
}a[229028];
map<int,int> mp[229028];
vector<int> T[229028];
queue<int> q;
void dfs(int id){
	a[id].I=a[id].u/R[id];
	if(!a[id].tag) return;
	else if(a[id].tag==1){
		a[T[id][0]].u=a[T[id][1]].u=a[id].u;
		dfs(T[id][0]);
		dfs(T[id][1]);//并联等压 
	}
	else{
		a[T[id][0]].u=a[id].u*R[T[id][0]]/R[id];
		a[T[id][1]].u=a[id].u-a[T[id][0]].u;
		dfs(T[id][0]);
		dfs(T[id][1]);//串联分压 
	}
}
int main(){
	cin>>n>>m;
	cnt=m;//cnt:缩图时新边的编号及总边数，显然不超过2m 
	for(int i=1,x,y,val;i<=m;++i){
		char typ;
		cin>>x>>y>>typ>>val;
		if(x==y){
			continue;//自环==滚木 不过应该没有自环 
		}
		if(typ=='P'){
			Pos=i;
			pos=x;
			d[x]+=2;
			d[y]+=2;
			U=val;//保证电源端点不会被删二度点 
		}
		else{
			if(!mp[x][y]){
				++d[x];
				++d[y];
				mp[x][y]=mp[y][x]=i;//mp:记录两点间边的序号 
				R[i]=val;
			}
			else{
				R[i]=val;
				int j=mp[x][y];
				R[++cnt]=val*R[j]/(val+R[j]);
				mp[x][y]=mp[y][x]=cnt;
				T[cnt].push_back(i);//T:缩图得到的树 
				T[cnt].push_back(j);
				a[cnt].tag=1;//1：并 处理掉重边 
			}
		}
	}
	for(int i=1;i<=n;++i) if(d[i]==2) q.push(i);
	while(!q.empty()){
		int x=q.front();
		q.pop();
		d[x]=0;
		int u=(*mp[x].begin()).first,id1=(*mp[x].begin()).second;
		mp[x].erase(u);
		mp[u].erase(x);
		int v=(*mp[x].begin()).first,id2=(*mp[x].begin()).second;
		mp[x].erase(v);
		mp[v].erase(x);
		++cnt;
		R[cnt]=R[id1]+R[id2];
		T[cnt].push_back(id1);
		T[cnt].push_back(id2);
		a[cnt].tag=2;//2：串 处理掉串联 
		if(mp[u][v]){
			int id3=mp[u][v];
			++cnt;
			mp[u][v]=mp[v][u]=cnt;
			--d[u];
			if(d[u]==2) q.push(u);
			--d[v];
			if(d[v]==2) q.push(v);
			T[cnt].push_back(cnt-1);
			T[cnt].push_back(id3);
			R[cnt]=R[cnt-1]*R[id3]/(R[cnt-1]+R[id3]); 
			a[cnt].tag=1;//若产生重边，去掉 
		}
		else mp[u][v]=mp[v][u]=cnt;
	}
	rt=(*mp[pos].begin()).second;
	a[rt].u=U;
	dfs(rt);
	Imx=-1.0;
	Imn=100000000.0;
	for(int i=1;i<=m;++i){
		if(i!=Pos){
			Imx=max(Imx,a[i].I);
			Imn=min(Imn,a[i].I);
		}//这里电源边的电流是滚木，后面用根节点数据单独处理 
	}
	Imx=max(Imx,U/R[rt]);
	Imn=min(Imn,U/R[rt]);
	printf("%.2lf\n%.2lf",Imx,Imn); 
	return 0;
}
```

# 说句题外话

~~A 了这道题，祝你们成功~~\
本做法是将题目视为在广义串并联图的缩图树上进行动态规划。我曾构思过一个类似但是更司凤的 idea，然后被以过于模板且随机区分为由大肆了。有一说一，这题的广义串并联图做法也的确是很模板的，主要是这个算法太吃图的性质了。
