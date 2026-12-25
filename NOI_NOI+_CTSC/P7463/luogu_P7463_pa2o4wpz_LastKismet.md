# Sol
首先这是一个很板的斯坦纳树问题，这里不对板子进行讲解，如有不会出门左转斯坦纳树模板。

关于建图，虽然很繁琐，但是很简单吧，直接模拟就行，详见代码部分。

然后一个问题就是这道题是点权，初始化时将关键点最小代价设作自己的点权、在 SPFA 或者其他方式更新的时候将边权视作对面的点权即可，注意在合并子树的时候根节点的点权被多算了一次，需要减去。

这里为了方便将初始点点权也视作了 $1$，最后答案减去 $1$ 即可。

# Code
```cpp
#define id(x,y) ((x)*mm+(y))

const int N=15*15+5,K=11;

int nn,mm;
int n,k;
vec<pii> G[N];
int p[K],f[N][1<<K];
queue<int> q;
bool inq[N];
void spfa(int s){
	while(!q.empty()){
		int x=q.front();q.pop();inq[x]=0;
		for(auto e:G[x]){
			int y=e.fir,v=e.sec;
			if(f[y][s]>f[x][s]+v){
				f[y][s]=f[x][s]+v;
				if(!inq[y])q.push(y),inq[y]=1;
			}
		}
	}
}
void solve(){
	repl(i,0,n)repl(j,0,1<<k)f[i][j]=inf;
	repl(i,0,k)f[p[i]][1<<i]=1;
	repl(s,1,1<<k){
		repl(i,0,n){
			for(int t=s&s-1;t;t=s&t-1)chmin(f[i][s],f[i][t]+f[i][s^t]-1);
			if(f[i][s]<inf)q.push(i),inq[i]=1;
		}
		spfa(s);
	}
	put(f[p[0]][(1<<k)-1]<inf?f[p[0]][(1<<k)-1]-1:-1);
}

int mdx[8]={-2,-1,1,2,2,1,-1,-2};
int mdy[8]={1,2,2,1,-1,-2,-2,-1};

inline void Main(){
	read(nn,mm);
	int x,y;char c;read(x,y,c);
	p[0]=id(x-1,y-1);
	repl(x,0,nn)repl(y,0,mm){
		if(c=='R'){
			repl(xx,x+1,nn)G[id(x,y)].pub({id(xx,y),1});
			per(xx,x-1,0)G[id(x,y)].pub({id(xx,y),1});
			repl(yy,y+1,mm)G[id(x,y)].pub({id(x,yy),1});
			per(yy,y-1,0)G[id(x,y)].pub({id(x,yy),1});
		}else if(c=='Q'){
			repl(xx,x+1,nn)G[id(x,y)].pub({id(xx,y),1});
			per(xx,x-1,0)G[id(x,y)].pub({id(xx,y),1});
			repl(yy,y+1,mm)G[id(x,y)].pub({id(x,yy),1});
			per(yy,y-1,0)G[id(x,y)].pub({id(x,yy),1});
			int xx,yy;
			for(xx=x+1,yy=y+1;xx<nn&&yy<mm;++xx,++yy)G[id(x,y)].pub({id(xx,yy),1});
			for(xx=x+1,yy=y-1;xx<nn&&yy>=0;++xx,--yy)G[id(x,y)].pub({id(xx,yy),1});
			for(xx=x-1,yy=y+1;xx>=0&&yy<mm;--xx,++yy)G[id(x,y)].pub({id(xx,yy),1});
			for(xx=x-1,yy=y-1;xx>=0&&yy>=0;--xx,--yy)G[id(x,y)].pub({id(xx,yy),1});
		}else if(c=='B'){
			int xx,yy;
			for(xx=x+1,yy=y+1;xx<nn&&yy<mm;++xx,++yy)G[id(x,y)].pub({id(xx,yy),1});
			for(xx=x+1,yy=y-1;xx<nn&&yy>=0;++xx,--yy)G[id(x,y)].pub({id(xx,yy),1});
			for(xx=x-1,yy=y+1;xx>=0&&yy<mm;--xx,++yy)G[id(x,y)].pub({id(xx,yy),1});
			for(xx=x-1,yy=y-1;xx>=0&&yy>=0;--xx,--yy)G[id(x,y)].pub({id(xx,yy),1});
		}else if(c=='N'){
			repl(k,0,8){
				int xx=x+mdx[k],yy=y+mdy[k];
				if(xx<0||xx>=nn||yy<0||yy>=mm)continue;
				G[id(x,y)].pub({id(xx,yy),1});
			}
		}else{
			rep(xx,x-1,x+1)rep(yy,y-1,y+1){
				if(xx<0||xx>=nn||yy<0||yy>=mm||xx==x&&yy==y)continue;
				G[id(x,y)].pub({id(xx,yy),1});
			}
		}
	}
	read(k);++k;
	repl(i,1,k)read(x,y),p[i]=id(x-1,y-1);
	n=nn*mm;
	solve();
}
```
