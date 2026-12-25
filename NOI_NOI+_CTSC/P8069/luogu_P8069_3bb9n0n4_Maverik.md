

拆成先手和后手点连边，倒着转移。能到达任意必败态的必胜，只能到达必胜态的必败。环若都指向必胜态，上面的状态都平局。

对于 L 形的处理，不妨记录一个点和 $8$ 个向量集合，这样 check 之类的就都不用脑子了。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef pair<int,int> pii;
const int maxn=1e5+10,n=4;
const int dx[5]={0,-1,1,0,0},dy[5]={0,0,0,-1,1};

int idx,start,deg[maxn],ans[maxn],fail[maxn];
vector<int>e[maxn],g[maxn];
inline void add(int x,int y){ g[x].push_back(y),e[y].push_back(x),deg[x]++; }
vector<int>dir[9];

char s[10][10],res[10][10];
int vis[10][10],arr[2][maxn];
inline bool inside(int x,int y){ return 0<=x&&x<n&&0<=y&&y<n; }

struct board{ int i0,j0,i1,j1,x0,y0,o0,x1,y1,o1; }sta[maxn];
int ID[4][4][4][4][4][4][8][4][4][8];
inline int id(board &st)
{
	return ID[st.i0][st.j0][st.i1][st.j1]
	[st.x0][st.y0][st.o0][st.x1][st.y1][st.o1];
} 
inline bool check(int i0,int j0,int i1,int j1,int x0,int y0,int o0,int x1,int y1,int o1)
{
	for(int i=0;i<n;i++) for(int j=0;j<n;j++) vis[i][j]=0;	
	vis[i0][j0]++,vis[i1][j1]++,vis[x0][y0]++,vis[x1][y1]++;
	for(auto d:dir[o0]){ x0+=dx[d],y0+=dy[d]; if(!inside(x0,y0)) return false; vis[x0][y0]++; }
	for(auto d:dir[o1]){ x1+=dx[d],y1+=dy[d]; if(!inside(x1,y1)) return false; vis[x1][y1]++; }
	int Cnt=0;
	for(int i=0;i<n;i++) for(int j=0;j<n;j++){ Cnt+=vis[i][j]; if(vis[i][j]>1) return false; }
	return Cnt==10;
}
inline void col(int x)
{
	auto [i0,j0,i1,j1,x0,y0,o0,x1,y1,o1]=sta[x];
	for(int i=0;i<n;i++) for(int j=0;j<n;j++) res[i][j]='.';	
	res[i0][j0]=res[i1][j1]='x',res[x0][y0]='#',res[x1][y1]='*';
	for(auto d:dir[o0]) x0+=dx[d],y0+=dy[d],res[x0][y0]='#';
	for(auto d:dir[o1]) x1+=dx[d],y1+=dy[d],res[x1][y1]='*';
}


inline void solve()
{
	dir[0]={2,4,4}; dir[1]={4,1,1};
	dir[2]={1,3,3}; dir[3]={3,2,2};
	dir[4]={1,4,4}; dir[5]={3,1,1};
	dir[6]={2,3,3}; dir[7]={4,2,2};
	
	for(int i0=0;i0<n;i0++) for(int j0=0;j0<n;j0++)
	for(int i1=0;i1<n;i1++) for(int j1=0;j1<n;j1++) if(i0!=i1 || j0!=j1)
	for(int x0=0;x0<n;x0++) for(int y0=0;y0<n;y0++) for(int o0=0;o0<8;o0++)
		if(x0!=i0 || y0!=j0) if(x0!=i1 || y0!=j1)
	for(int x1=0;x1<n;x1++) for(int y1=0;y1<n;y1++) for(int o1=0;o1<8;o1++)
		if(x0!=x1 || y0!=y1) if(i0!=x1 || j0!=y1) if(i1!=x1 || j1!=y1)
	if(check(i0,j0,i1,j1,x0,y0,o0,x1,y1,o1))
		ID[i0][j0][i1][j1][x0][y0][o0][x1][y1][o1]=++idx,
		sta[idx]=(board){i0,j0,i1,j1,x0,y0,o0,x1,y1,o1};
	for(int i=0;i<n;i++) cin>>s[i];	
	for(int i=1;i<=idx;i++)
	{
		col(i); bool flag=true;
		for(int x=0;x<n;x++) for(int y=0;y<n;y++) if(res[x][y]!=s[x][y]) flag=false;
		if(flag){ start=i; break; }
	}

	queue<pii>q; q.push(pii(0,start));
	while(!q.empty())
	{
		pii p=q.front(); q.pop();
		
		board nxt=sta[p.second];
		if(p.first==0)
		{
			for(int i=0;i<4;i++) for(int j=0;j<4;j++) for(int o=0;o<8;o++)
			{
				nxt=sta[p.second],nxt.x0=i,nxt.y0=j,nxt.o0=o;
				int nxt_id=id(nxt),to;
				if(nxt_id && nxt_id!=p.second)
				{
					for(int x=0;x<4;x++) for(int y=0;y<4;y++)
					{
						nxt.i0=x,nxt.j0=y,to=id(nxt);
						if(to)
						{
							add(p.second,to+idx);
							if(!arr[1][to]) arr[1][to]=true,q.push(pii(1,to));
						}
					}
					nxt.i0=sta[p.second].i0,nxt.j0=sta[p.second].j0;
					for(int x=0;x<4;x++) for(int y=0;y<4;y++)
					{
						nxt.i1=x,nxt.j1=y,to=id(nxt);
						if(to)
						{
							add(p.second,to+idx);
							if(!arr[1][to]) arr[1][to]=true,q.push(pii(1,to));
						}
					}
					nxt.i1=sta[p.second].i1,nxt.j1=sta[p.second].j1;
				}
			}
		}
		else
		{
			for(int i=0;i<4;i++) for(int j=0;j<4;j++) for(int o=0;o<8;o++)
			{
				nxt=sta[p.second],nxt.x1=i,nxt.y1=j,nxt.o1=o;
				int nxt_id=id(nxt),to;
				if(nxt_id && nxt_id!=p.second)
				{
					for(int x=0;x<4;x++) for(int y=0;y<4;y++)
					{
						nxt.i0=x,nxt.j0=y,to=id(nxt);
						if(to)
						{
							add(p.second+idx,to);
							if(!arr[0][to]) arr[0][to]=true,q.push(pii(0,to));
						}
					}
					nxt.i0=sta[p.second].i0,nxt.j0=sta[p.second].j0;
					for(int x=0;x<4;x++) for(int y=0;y<4;y++)
					{
						nxt.i1=x,nxt.j1=y,to=id(nxt);
						if(to)
						{
							add(p.second+idx,to);
							if(!arr[0][to]) arr[0][to]=true,q.push(pii(0,to));
						}
					}
					nxt.i1=sta[p.second].i1,nxt.j1=sta[p.second].j1;
				}
			}
		}
	}


	queue<int>Q;
	for(int i=1;i<=2*idx;i++) if(!deg[i]) Q.push(i);
    while(!Q.empty())
    {
        int x=Q.front(); Q.pop();
		if(ans[x]) continue;
		for(auto y:g[x]) if(ans[y]<0) { fail[x]=y,ans[x]=1; break; }
		if(!ans[x]) ans[x]=-1;
		for(auto y:e[x]){ deg[y]--; if(!deg[y] || ans[x]<0) deg[y]=0,Q.push(y); }
    }

	if(ans[start]>0)
	{
		col(fail[start]-idx);
		for(int i=0;i<n;i++,cout<<'\n') for(int j=0;j<n;j++) cout<<res[i][j];
	}
	else if(ans[start]==0) cout<<"No winning move\nDraw\n";
	else cout<<"No winning move\nLosing\n";
}

signed main()
{
	ios::sync_with_stdio(false);cin.tie(NULL);
	solve();
}
```
