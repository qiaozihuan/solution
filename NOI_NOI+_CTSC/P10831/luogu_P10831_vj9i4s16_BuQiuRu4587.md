分享一个神秘做法，鉴定为不自适应交互库。

大体思路是，考虑先得到一些的点的导出子图，再往里面加点得到整个图。

我们可以先通过暴力得到一个点集 $G$ 的导出子图，这个点集的大小要尽可能小，因为这是暴力得到的，策略必然不优，推算一下可以先得到 $5$ 个点的导出子图连边情况，这是因为我们把所有这 $5$ 个点构成的三元组询问一下，把每一个三元组看成一个方程，由于 $\binom{5}{3}=\binom{5}{2}$，方程组数量刚好是未知数，必然可以唯一确定这些边的存在情况，我们可以直接爆搜搜出来。

然后考虑加入一个点 $x$ 进入集合 $G$，得到新的集合 $G^\prime$，也就是说，对于所有 $G$ 中的节点 $y$，求出边 $(x,y)$ 是否存在。

那么马上可以想到一个比较暴力的做法，我们使用颜色 $col_i$ 表示 $(i,x)$ 这条边是否存在，我们固定一个点 $z\in G$，枚举所有 $y\in G$，询问三元组 $(x,y,z)$，可以得到 $col_y+col_z$ 的值，如果值是 $0$ 或 $2$ 我们直接确定了 $col_y$。否则，我们知道了如果 $col_z=1$，则 $col_y=0$，如果 $col_z=0$，则 $col_y=1$。这看起来就特别像一个 2-sat 问题，但是这玩意性质很好，我们直接连边 $y,z$，表示它们特别的关系。

在刚刚的操作结束后，我们得到了一个联通块（联通块是个菊花），和一些已经确定颜色的点。

假如存在一个确定颜色的点，那么显然 $col_z$ 也确定了，那么直接已 $z$ 为起点，黑白染色联通块即可。

否则，我们拿出来两个点 $y,z$，使得它们在联通块上距离为 $2$，它们的颜色必然相同，然后询问 $(x,y,z)$，得到 $col_y,col_z$，再次黑白染色即可。

这样做的询问次数是可以卡到刚好 $\binom{n}{2}=4950$ 次的，无法通过。我没办法了，直接考虑随机化乱搞。

考虑优化刚刚的做法，发现只有询问得到了 $col_y=col_z$ 是可以优化的，因为这一次询问你就确定了两个点 $y,z$ 的值，这实在是太有性价比了，感觉这个做法很有前途。

让我们大致估算一下（在全部随机的情况下）这样的代价是多少，首先计算询问一次使得 $col_y=col_z$ 的概率，设这张图的稀疏程度为 $a=\dfrac{m}{\binom{n}{2}}$，$m$ 是图的边数，那么概率是 $a^2+(1-a)^2$，通过基本不等式得到这个概率的最小值是 $\frac{1}{2}$，当 $a=\frac{1}{2}$ 时取到，那么一次询问期望可以得到 $\frac{1}{2}\times 2+\frac{1}{2}\times 2=\frac{3}{2}$ 个点的颜色，也就是期望 $\frac{2}{3}\binom{n}{2}$ 次询问得到整张图。

然后看看正解的询问次数 $3400=\frac{2}{3}\binom{n}{2}+100$，甚至给你多留了 $100$ 次询问来调整期望的误差，感觉稳了啊。

然后考虑如何实现这个做法，首先我们肯定是不能固定 $z$ 再枚举 $y$ 了，因为要满足这个随机的性质，每次选取的 $y,z$ 必须满足 $y,z$ 分布足够均匀且 $y,z$ 在图上不联通（图指的是建出来最后黑白染色的图）。那么我们可以先把 $(i,i+1,x)$ 全部询问一遍，如果这两个点的颜色直接确定了就把 $i,i+1$ 都删掉，否则连边 $(i,i+1)$，将 $i$ 从序列中删掉，重复这个操作，直到最后中只剩一个数，最后的联通块是一棵树，处理方法和刚刚是类似的，这样做一轮的复杂度显然是 $O(n)$，那么做 $n$ 轮复杂度就是 $O(n^2)$，做完了。

实现了一下代码，最开始打乱了所有点的编号，询问次数爆了一点，然后删掉了随机，按顺序处理点就过了，询问最多的点是 $3333$ 次，鉴定为数据随机，交互库没有自适应，我随机种子太菜了。

```cpp
#include<bits/stdc++.h>
using namespace std;
mt19937 rd(time(NULL));
bool hidden[105][105];
int cnt=0;
int ask(int x,int y,int z){
	cnt++;
	cout<<"? "<<x<<" "<<y<<' '<<z<<endl;
	int ret;
	cin>>ret;
//	ret=hidden[x][y]+hidden[z][y]+hidden[x][z];
	return ret;
}
int n=100;
int p[105];
int fir[6][6][6];
int e[105][105],edlflf;
void dfs(int x,int y){
	if(edlflf==1) return ;
	if(x==6){
		bool flag=1;
		for(int i=1;i<=5;i++){
			for(int j=1;j<i;j++){
				for(int k=1;k<j;k++){
					int num=e[i][j]+e[j][k]+e[i][k];
					if(num!=fir[i][j][k]){
						flag=0;break;
					}
				}
			}
		}
		if(flag==1){
			edlflf=1;
		}
		return ;
	}
	if(y==x){
		dfs(x+1,1);
		return ;
	} 
	e[x][y]=0;
	dfs(x,y+1);
	if(edlflf) return ;
	e[x][y]=1;
	dfs(x,y+1);
	if(edlflf) return ;
}
int ans[105][105];
void getans(){
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			e[i][j]=e[j][i];
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(i==j) e[i][j]=0;
			ans[p[i]][p[j]]=e[i][j];
		}
	}
	cout<<"!"<<endl;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			cout<<ans[i][j];
		}cout<<'\n';
	}
//	cout<<'\n';
//	for(int i=1;i<=n;i++){
//		for(int j=1;j<=n;j++){
//			cout<<hidden[i][j];
//		}cout<<'\n';
//	}
//	for(int i=1;i<=n;i++){
//		for(int j=1;j<=n;j++){
//			cout<<(hidden[i][j]==ans[i][j]);
//		}cout<<'\n';
//	}
	return ;
}
struct edge{
	int from,to;
}E[105<<1];int head[105],siz;
bool Ed[105][105];
void addedge(int x,int y){
	E[++siz].to=y;
	E[siz].from=head[x],head[x]=siz;
}
void dfs(int now,int F,int col){
	e[F][now]=col;
	for(int i=head[now];i;i=E[i].from){
		int u=E[i].to;
		if(e[F][u]!=-1) continue;
		dfs(u,F,col^1);
	}
}
int main(){
	for(int i=1;i<=n;i++){
		for(int j=1;j<i;j++) e[i][j]=-1;
	}
	for(int i=1;i<=n;i++) p[i]=i;
//	shuffle(p+1,p+1+n,rd);
	for(int i=1;i<=n;i++){
		for(int j=1;j<i;j++){
			hidden[i][j]=hidden[j][i]=rd()&1;
		}
	}
	for(int i=1;i<=5;i++){
		for(int j=1;j<i;j++){
			for(int k=1;k<j;k++){
				int ans=ask(p[i],p[j],p[k]);
				fir[i][j][k]=ans;
			}
		}
	}
	dfs(1,1);
	int c1=0,c2=0;
	for(int i=6;i<=n;i++){
		vector<int> vec;
		for(int j=1;j<i;j++) vec.push_back(j);
		while(vec.size()>1){
			vector<int> nxt;
			for(int j=0;j<vec.size();j+=2){
				if(j+1<vec.size()){
					int u=vec[j],v=vec[j+1];
					int ret=ask(p[i],p[u],p[v])-e[u][v]-e[v][u];
					if(ret==0){
						dfs(u,i,0),dfs(v,i,0);
					}
					else if(ret==2){
						dfs(u,i,1),dfs(v,i,1);
					}
					else{
						addedge(u,v);addedge(v,u);
						nxt.push_back(v);
					}
				}
				else{
					nxt.push_back(vec[j]);
				}
			}
			vec=nxt;
		}
		if(vec.size()==1){
			int P=0;
			for(int j=1;j<i;j++){
				if(e[i][j]!=-1){
					P=j;break;
				}
			}
			if(P){
				for(int j=1;j<i;j++){
					if(e[i][j]!=-1) continue;
					int ret=ask(p[i],p[j],p[P])-e[i][P]-e[j][P]-e[P][j];
					if(ret==0){
						dfs(j,i,0);
					}
					else dfs(j,i,1);
				}
			}
			else
			for(int j=1;j<i;j++){
				int p1=0,p2=0;
				for(int k=head[j];k;k=E[k].from){
					int u=E[k].to;
					if(!p1) p1=u;
					else p2=u;
				}
				if(!p2) continue;
				int ret=ask(p[i],p[p1],p[p2])-e[p1][p2]-e[p2][p1];
				if(ret==0){
					dfs(p1,i,0);
				}
				else{
					dfs(p1,i,1);
				}
			}
		}
		for(int j=1;j<=n;j++){
			head[j]=0;
		}
		for(int j=1;j<=siz;j++){
			E[j].from=E[j].to=0;
		}siz=0;
	}
	getans();
//	cerr<<cnt<<' '<<c1<<" "<<c2;
}
```
