# Solution

貌似没有人提到决策单调性？

考虑求出每个点到最近的关键点的距离 $dis_{i,j}$。求出 $dis$ 数组之后，我们就可以按照 $dis$ 倒序加入，用并查集维护连通性，就可以求解出答案。

---------

不妨求出所有 $(i,j)$ 左侧的点到他的最小距离（这里的坐标用的是平面直角坐标系）。

按照列的顺序扫描。对于当前行来说，它有若干个可能的决策点 $(i_1,j_1)$、$(i_2,j_2)$、$\cdots$。不妨设 $i_1 < i_2 < \cdots$（如果有 $i$ 相同的节点，保留 $j$ 和当前行最接近的那个）

我们发现，这些点之间显然具有决策单调性。

因此可以二分队列实现。不过发现我们需要二分的结构实际上是两个点垂直平分线和一条水平线的交点，可以 $O(1)$ 计算。

那么总的复杂度就是 $O(nm)$。（把并查集当做 $O(1)$。）

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(register int i=(a);i<=(b);++i)
#define roff(i,a,b) for(register int i=(a);i>=(b);--i)
using namespace std;
const int MAXN=1000+10;
int n,m,q,ans[MAXN][MAXN];
bool a[MAXN][MAXN];
struct INFO {int l,r,x,y;}st[MAXN][MAXN];
int hd[MAXN],tl[MAXN];
#define max(a,b) ((a)>(b)?a:b)
#define min(a,b) ((a)<(b)?a:b)
inline int find_better(const int lstx,const int lsty,const int nwx,const int nwy,const int y) {
    if(abs(y-nwy)<=abs(y-lsty)) return nwx;
    int fz=nwx*nwx+(nwy-y)*(nwy-y)-lstx*lstx-(lsty-y)*(lsty-y);
    int fm=(nwx-lstx)<<1,xmn=fz/fm+1;
    xmn=max((int)xmn,nwx);
    xmn=min(xmn,m+1);
    return xmn;
}
inline void update(const int y,const int nwx,const int nwy) {
    if(hd[y]>tl[y]) return st[y][++tl[y]]={nwx,m,nwx,nwy},void();
    int lst=m+1;
    while(hd[y]<=tl[y]) {
        int nxt=find_better(st[y][tl[y]].x,st[y][tl[y]].y,nwx,nwy,y);
        if(nxt>st[y][tl[y]].r) break ;
        else if(nxt<=st[y][tl[y]].l) lst=st[y][tl[y]].l,tl[y]--; 
        else {lst=nxt,st[y][tl[y]].r=nxt-1;break ;}
    }
    if(lst!=m+1) st[y][++tl[y]]={lst,m,nwx,nwy};
    return ;
}
inline void flip(void) {ffor(i,1,n) ffor(j,1,m) if(m-j+1>=j) swap(a[i][j],a[i][m-j+1]);return ;}
inline int get(void) {
    char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    return ch-'0';  
}
int sx,sy,tx,ty,lst[MAXN],nxt[MAXN];
inline int dis(const int Ax,const int Ay,const int Bx,const int By) {
    return (Ax-Bx)*(Ax-Bx)+(Ay-By)*(Ay-By);
}
void calc(int op) {
    ffor(i,1,n) hd[i]=1,tl[i]=0;
    ffor(j,1,m) {
        int cnt=0;
        ffor(i,1,n) cnt|=a[i][j];
        if(cnt) {
            lst[0]=nxt[n+1]=0;
            ffor(i,1,n) if(a[i][j]) lst[i]=i;
            else lst[i]=lst[i-1];
            roff(i,n,1) if(a[i][j]) nxt[i]=i;
            else nxt[i]=nxt[i+1];
            ffor(i,1,n) {
                int near=n+n+n+n;
                if(lst[i]!=0&&abs(lst[i]-i)<abs(near-i)) near=lst[i];
                if(nxt[i]!=0&&abs(nxt[i]-i)<abs(near-i)) near=nxt[i];
                update(i,j,near);
            }
        }
        ffor(i,1,n) {
            while(hd[i]<=tl[i]&&st[i][hd[i]].r<j) hd[i]++;
            if(hd[i]<=tl[i]) {
				int val=dis(st[i][hd[i]].x,st[i][hd[i]].y,j,i);
				if(!op) ans[i][j]=min(ans[i][j],val);
				else ans[i][m-j+1]=min(ans[i][m-j+1],val);
			}
        }
    }
    return ;
}
int id[MAXN][MAXN],fa[MAXN*MAXN];
int find(int k) {return (fa[k]==k)?k:(fa[k]=find(fa[k]));}
vector<int> upd[MAXN*MAXN*2];
const int dx[4]={1,-1,0,0},dy[4]={0,0,1,-1};
void merge(int u,int v) {
	return fa[find(v)]=find(u),void();	
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>sx>>sy>>tx>>ty>>q;
	ffor(i,1,q) {int x,y;cin>>x>>y,a[x][y]=1;}
	memset(ans,0x3f,sizeof(ans));
	calc(0),flip(),calc(1);
	ffor(i,1,n) ffor(j,1,m) id[i][j]=(i-1)*m+j;
	ffor(i,1,n*m) fa[i]=i;
	ffor(i,1,n) ffor(j,1,m) upd[ans[i][j]].push_back(id[i][j]);
	if(sx==tx&&sy==ty) return cout<<ans[sx][sy],0;
	roff(i,2000000,0) {
		for(auto tmp:upd[i]) {
			int x=(tmp-1)/m+1,y=tmp-(x-1)*m;
			ffor(d,0,3) {
				if(x+dx[d]<1||x+dx[d]>n||y+dy[d]<1||y+dy[d]>m) continue ;
				int nx=x+dx[d],ny=y+dy[d];
				if(ans[nx][ny]>=i) merge(id[x][y],id[nx][ny]);		
			}
		}
		if(find(id[sx][sy])==find(id[tx][ty])) return cout<<i,0;
	}
    return 0;
}
```
