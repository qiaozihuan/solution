NOIP 模拟赛 T3，但却是四题中最简单的。

考虑 $2\times 2$ 的矩形内的几种情况：
1. 两条对角线上的都不在同一个公司。
2. 一条对角线上的在同一个公司，且在同一个连通块内。
3. 两条对角线上的都在同一个公司，有一条对角线上的在同一个连通块内。
4. 两条对角线上的都在同一个公司，且都不在同一个连通块内。

对于情况 $1,2$，无视即可。情况 $3$，用斜杠连接即可。情况 $4$，用斜杠连随便一条对角线即可，除非无解。

:::info[对于情况 $4$ 处理方式的证明]
首先，假设必须用 ``\`` 才能使得有解。

因为有解，所以需要 ``/`` 的那一条对角线肯定在其他地方被用斜杠连接了，而连接处紧挨着它，即下面这种图：

![](https://cdn.luogu.com.cn/upload/image_hosting/8ey7jyu2.png)\
（其他情况跟上图本质相同）

容易发现，在上面图中，无论你使用 ``/`` 还是 ``\`` 都是有解的，即命题矛盾。
:::
然后维护连通块即可，并查集刚好胜任。

赛时脑抽，用 bfs 暴力维护连通块，写了个 $O(n^4)$ 的暴力……
:::success[$O(n^4)$]
```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int maxn=1e3+10;
int n,m;
char ch[maxn][maxn];
int dx[]={1,0,-1,0,1,1,-1,-1},dy[]={0,1,0,-1,1,-1,1,-1};
int id[maxn][maxn],cnt;
int siz[maxn*maxn];
inline int bfs1(int x,int y,char c){
	int tot=1;
	queue<pair<int,int>> q;
	q.push({x,y});
	id[x][y]=cnt;
	while(!q.empty()){
		pair<int,int> top=q.front(); q.pop();
		for(int i=0;i<4;i++){
			int ddx=top.first+dx[i],ddy=top.second+dy[i];
			if(ddx&&ddx<=n&&ddy&&ddy<=m&&!id[ddx][ddy]&&ch[ddx][ddy]==c){
				id[ddx][ddy]=cnt;
				q.push({ddx,ddy});
				tot++;
			}
		}
	}
	return tot;
}
inline void change(int x,int y,int od,int nw){
	queue<pair<int,int>> q;
	q.push({x,y});
	id[x][y]=nw;
	while(!q.empty()){
		pair<int,int> top=q.front(); q.pop();
		for(int i=0;i<8;i++){
			int ddx=top.first+dx[i],ddy=top.second+dy[i];
			if(ddx&&ddx<=n&&ddy&&ddy<=m&&id[ddx][ddy]==od){
				id[ddx][ddy]=nw;
				q.push({ddx,ddy});
			}
		}
	}
}
char ans[maxn][maxn];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int T,tot=1;
	cin>>T;
	while(T--){
        cout<<"Case #"<<tot<<": "; tot++;
		cnt=0;
		memset(id,0,sizeof(id));
		cin>>n>>m;
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++) cin>>ch[i][j];
		}
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				if(id[i][j]) continue;
				cnt++;
				siz[cnt]=bfs1(i,j,ch[i][j]);
			}
		}
		for(int i=1;i<n;i++){
			for(int j=1;j<m;j++){
				if(ch[i][j]==ch[i+1][j+1]&&id[i][j]!=id[i+1][j+1]){
					if(siz[id[i][j]]<siz[id[i+1][j+1]]){
						change(i+1,j+1,id[i+1][j+1],id[i][j]);
						siz[id[i][j]]+=siz[id[i+1][j+1]]; siz[id[i+1][j+1]]=0;
					}
					else{
						change(i,j,id[i][j],id[i+1][j+1]);
						siz[id[i+1][j+1]]+=siz[id[i][j]]; siz[id[i][j]]=0;
					}
					ans[i][j]='\\';
				}
				else if(ch[i+1][j]==ch[i][j+1]&&id[i+1][j]!=id[i][j+1]){
					if(siz[id[i+1][j]]<siz[id[i][j+1]]){
						change(i,j+1,id[i][j+1],id[i+1][j]);
						siz[id[i+1][j]]+=siz[id[i][j+1]]; siz[id[i][j+1]]=0;
					}
					else{
						change(i+1,j,id[i+1][j],id[i][j+1]);
						siz[id[i][j+1]]+=siz[id[i+1][j]]; siz[id[i+1][j]]=0;
					}
					ans[i][j]='/';
				}
				else ans[i][j]='.';
			}
		}
		int ida=0,idb=0,fl=0;
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				if(ch[i][j]=='A'&&!ida) ida=id[i][j];
				else if(ch[i][j]=='B'&&!idb) idb=id[i][j];
				else if(ch[i][j]=='A'&&ida){
					if(id[i][j]!=ida){
						cout<<"No\n"; fl=1;
						break;
					}
				}
				else if(ch[i][j]=='B'&&idb){
					if(id[i][j]!=idb){
						cout<<"No\n"; fl=1;
						break;
					}
				}
			}
			if(fl) break;
		}
		if(fl) continue;
		cout<<"Yes\n";
		for(int i=1;i<n;i++){
			for(int j=1;j<m;j++) cout<<ans[i][j];
			cout<<endl;
		}
	}
	return 0;
}
```
:::
:::success[$O(n^2\alpha(nm))$]
```cpp
#include<bits/stdc++.h>
#define endl '\n'
using namespace std;
const int maxn=1e3+10;
int n,m;
char ch[maxn][maxn];
int dx[]={1,0,-1,0},dy[]={0,1,0,-1};
int id[maxn][maxn],cnt;
int fa[maxn*maxn]; 
void bfs(int x,int y,char c){
	queue<pair<int,int>> q;
	q.push({x,y});
	id[x][y]=cnt;
	while(!q.empty()){
		pair<int,int> top=q.front(); q.pop();
		for(int i=0;i<4;i++){
			int ddx=top.first+dx[i],ddy=top.second+dy[i];
			if(ddx&&ddx<=n&&ddy&&ddy<=m&&!id[ddx][ddy]&&ch[ddx][ddy]==c){
				id[ddx][ddy]=cnt;
				q.push({ddx,ddy});
			}
		}
	}
}//bfs找连通块 
int find(int x){
	if(fa[x]==x) return fa[x];
	return fa[x]=find(fa[x]);
}
void merge(int u,int v){
	fa[find(u)]=find(v);
}//并查集 
char ans[maxn][maxn];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int T,tot=1;
	cin>>T;
	while(T--){
		cout<<"Case #"<<tot<<": "; tot++;
		cnt=0;
		memset(id,0,sizeof(id));
		cin>>n>>m;
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++) cin>>ch[i][j];
		}
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				if(id[i][j]) continue;
				cnt++;
				bfs(i,j,ch[i][j]);
			}
		}
		for(int i=1;i<=cnt;i++) fa[i]=i;
		for(int i=1;i<n;i++){
			for(int j=1;j<m;j++){
				if(ch[i][j]==ch[i+1][j+1]&&find(id[i][j])!=find(id[i+1][j+1])){
					fa[find(id[i][j])]=find(id[i+1][j+1]);
					ans[i][j]='\\';
				}
				else if(ch[i+1][j]==ch[i][j+1]&&find(id[i+1][j])!=find(id[i][j+1])){
					fa[find(id[i+1][j])]=find(id[i][j+1]);
					ans[i][j]='/';
				}
				else ans[i][j]='.';
			}
		}
		int ida=0,idb=0,fl=0;
		for(int i=1;i<=n;i++){//验证是否为解 
			for(int j=1;j<=m;j++){
				if(ch[i][j]=='A'&&!ida) ida=find(id[i][j]);
				else if(ch[i][j]=='B'&&!idb) idb=find(id[i][j]);
				else if(ch[i][j]=='A'&&ida){
					if(find(id[i][j])!=ida){
						cout<<"IMPOSSIBLE\n"; fl=1;
						break;
					}
				}
				else if(ch[i][j]=='B'&&idb){
					if(find(id[i][j])!=idb){
						cout<<"IMPOSSIBLE\n"; fl=1;
						break;
					}
				}
			}
			if(fl) break;
		}
		if(fl) continue;
		cout<<"POSSIBLE\n";
		for(int i=1;i<n;i++){
			for(int j=1;j<m;j++) cout<<ans[i][j];
			cout<<endl;
		}
	}
	return 0;
}
```
:::
