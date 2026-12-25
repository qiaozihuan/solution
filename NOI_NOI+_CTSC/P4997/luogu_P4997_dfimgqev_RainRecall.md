我不太好评价这题。你说它难，代码只有 $88$ 行。你说它简单，我做了将近 $1$ 年……

____

这是一个很好的模拟题。首先原本题目定义的“气”并不利于我们做题（第一版代码挂的原因）。

所以我们定义一个联通块的气为它的所有棋子周围空格数之和，这样后面操作很方便，而且气没了也就代表了连通块会被吃掉。

你直接模拟就会获得大大的 TLE，即使加了并查集优化这个过程也不行（第二、三版代码挂的原因）。

但是你发现如果一个位置这个时候放不了一种颜色的子，那它以后永远也放不了（因为游戏不允许提子）。所以可以记录一下，下次直接从上次走到的地方后面开始走就行。

然后判断是否可以放子时有些地方要注意：

- 你要先把气加起来再判断。

- 你如果放在这里不行的话，需要把周围减去的气加回来。

### AC code

```cpp
#include<bits/stdc++.h>
#define N 2005
using namespace std;
int n,qx[2],qy[2],cnt,yhb[N],t,now,qi[N*N*2],f[N*N*2],vis[N][N],w[4][2]={{0,1},{1,0},{0,-1},{-1,0}};
//X:0  O:1
set<int>s; 
int find(int x){
	if(f[x]==x)return x;
	return f[x]=find(f[x]);
}
bool U(int x,int y){
	int px=find(x),py=find(y);
	if(px!=py)f[px]=py;
	return px!=py;
}
int go(int x,int y){
	return (x-1)*n+y;
}
char a[N][N],u[2]={'X','O'};
void dfs(int x,int y,int k,char c){
	for(int i=0;i<4;++i){
		int px=x+w[i][0],py=y+w[i][1];
		if(a[px][py]=='.')++cnt;
		if(!vis[px][py]&&a[px][py]==c){
			U(k,go(px,py));vis[px][py]=1;dfs(px,py,k,c);
		}
	}
}
int main(){
	cin>>n;
	for(int i=1;i<=n*n*2;++i)f[i]=i;
	for(int i=1;i<=n;++i){
		for(int j=1;j<=n;++j)cin>>a[i][j];
	}
	for(int i=1;i<=n;++i){
		for(int j=1;j<=n;++j){
			if(a[i][j]!='.'&&!vis[i][j]){
				cnt=0;
				vis[i][j]=1;dfs(i,j,go(i,j),a[i][j]);
				qi[find(go(i,j))]=cnt;
			}
		}
	}
	qx[0]=qx[1]=qy[0]=qy[1]=1;
	while(1){
		int x=qx[now],y=qy[now];
		while(x<=n){
			int f=0,sp=0;
			if(a[x][y]!='.')f=1;
			s.clear();
			for(int i=0;i<4;++i){
				int px=x+w[i][0],py=y+w[i][1];
				if(a[px][py]==u[now])s.insert(find(go(px,py))),qi[find(go(px,py))]--;
				if(a[px][py]==u[!now]){
					qi[find(go(px,py))]--;
					if(qi[find(go(px,py))]<=0)f=1;
				}
				if(a[px][py]=='.')++sp;
			}
			t=0;
			for(auto i:s)yhb[++t]=i;
			if(!f){
				int ans=0;
				for(int i=1;i<=t;++i)ans+=qi[yhb[i]];
				if(ans+sp<=0)goto R;
				for(int i=1;i<=t;++i)U(go(x,y),yhb[i]);
				qi[find(go(x,y))]=ans+sp;
				break;
			}
			R:for(int i=0;i<4;++i){
				int px=x+w[i][0],py=y+w[i][1];
				if(a[px][py]==u[now])++qi[find(go(px,py))];
				if(a[px][py]==u[!now])++qi[find(go(px,py))];
			}
			if(y==n)++x,y=1;
			else ++y;
		}
		if(x>n)break;
		cout<<x<<" "<<y<<'\n';
		a[x][y]=u[now];
		if(y==n)++x,y=1;
		else ++y;
		qx[now]=x,qy[now]=y;
		now=!now;
	}
	cout<<"-1 -1\n";
	return 0;
} 
```
最后祝大家新年快乐！
