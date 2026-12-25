神秘三合一题目，作为模拟赛 T1 被它卡死了。

# TypeA

比较经典的问题，这里简要说下：

将棋盘黑白交替染色，除去不能放的格子外将黑格与四连通的格子连边。

容易发现同色格子间不会连边，即建出的图为二分图，答案就是最大匹配。

代码用的是最大流实现。

:::info[Code]
```cpp
namespace TypeA{
	const int dx[]={0,0,1,-1};
	const int dy[]={1,-1,0,0};
	int n,m;bool Tag[105][105];
	int to(int x,int y){return (x-1)*m+y;}
	namespace Network{
		const int N=10005;
		struct edge{int x,w,id;};
		queue<int>q;
		vector<edge>s[N];
		int S,T,maxflow,gap[N],dep[N];
		static void add(int u,int v,int w){
			int id1=s[u].size();
			int id2=s[v].size();
			s[u].push_back({v,w,id2});
			s[v].push_back({u,0,id1});
		}
		void bfs(){
			memset(gap,0,sizeof gap);
			memset(dep,-1,sizeof dep);
			gap[dep[T]=0]=1,q.push(T);
			while(!q.empty()){
				int x=q.front();q.pop();
				for(auto p:s[x]) if(!~dep[p.x])
					q.push(p.x),gap[dep[p.x]=dep[x]+1]++;
			}
		}
		int dfs(int x,int flow){
			if(x==T) return
				maxflow+=flow,flow;
			int res=0;
			for(auto &p:s[x])
				if(p.w&&dep[p.x]+1==dep[x]){
					int t=dfs(p.x,min(flow-res,p.w));
					p.w-=t,s[p.x][p.id].w+=t,res+=t;
					if(res==flow) return res;
				}
			gap[dep[x]]--,gap[++dep[x]]++;
			if(!gap[dep[x]-1]) dep[S]=n;
			return res;
		}
		int ISAP(int s,int t,int tot){
			maxflow=0,S=s,T=t,n=tot,bfs();
			while(dep[S]<n) dfs(S,INT_MAX);
			return maxflow;
		}
	}
	void solve(){
		n=to_int(S_n),m=to_int(T_m);
		int S,T;T=(S=n*m+1)+1;
		for(int i=1;i<=K;i++) Tag[X[i]][Y[i]]=true;
		for(int i=1;i<=n;i++)
			for(int j=1;j<=m;j++){
				if(Tag[i][j]) continue;
				if(i+j&1){
					Network::add(S,to(i,j),1);
					for(int k=0;k<4;k++){
						int x=i+dx[k],y=j+dy[k];
						if(x&&y&&x<=n&&y<=m&&!Tag[x][y])
							Network::add(to(i,j),to(x,y),1);
					}
				}
				else Network::add(to(i,j),T,1);
			}
		printf("%d",Network::ISAP(S,T,n*m+2));
	}
}
```
:::

# TypeB

看数据范围应该就知道是找规律，事实上一定能将除不可放格外全填满，答案为 $\dfrac{nm-1}{3}$。

考虑归纳证明：

$n=m=2$ 时易知有解。

当 $n=m>2$ 时，由于 $n,m$ 都是二的次幂，所以一定能将其分成四份，可以在在中间放一块，缺口朝向有不可放格的那一份（如图所示，蓝格为不可放格，紫格为放的方块）：

![](https://cdn.luogu.com.cn/upload/image_hosting/ofw018cp.png)

这样问题就变成了相同的子问题，重复以上过程即可证明。

但注意到数据范围 $n=m\le 2^{200000}\approx 10^{60206}$，直接 $\mathcal O(l^2)(l=\log_{10}n)$ 高精度乘法过不去。

压位高精可能能过，我写的是 FFT 优化。

:::info[Code]
```cpp
namespace TypeB{
	const int N=200005;
	const double Tau=2*acos(-1);
	using T=complex<double>;
	T a[N],b[N];int ans[N],pos[N];
	void FFT(T *a,int n,int op){
		for(int i=0;i<n;i++) pos[i]=(pos[i>>1]>>1)|(i&1?n>>1:0);
		for(int i=0;i<n;i++) if(i<pos[i]) swap(a[i],a[pos[i]]);
		for(int i=2;i<=n;i<<=1){
			T t={1,0},w={cos(op*Tau/i),sin(op*Tau/i)};
			for(int j=0;j<n;j+=i,t={1,0})
				for(int k=j;k<(i>>1)+j;k++,t*=w){
					T x=a[k],y=t*a[(i>>1)+k];
					a[k]=x+y,a[(i>>1)+k]=x-y;
				}
		}
		if(op==-1) for(int i=0;i<n;i++) a[i]/=n;
	}
	void solve(){
		int n=(1<<__lg(S_n.size()+T_m.size())+1);
		for(int i=0,j=S_n.size()-1;~j;i++,j--) a[i]={S_n[j]^48,0};
		for(int i=0,j=T_m.size()-1;~j;i++,j--) b[i]={T_m[j]^48,0};
		FFT(a,n,1),FFT(b,n,1);for(int i=0;i<n;i++) a[i]*=b[i];
		FFT(a,n,-1);for(int i=0;i<n;i++) ans[i]=a[i].real()+0.5;
		for(int i=0;ans[i]>10;i++) ans[i+1]+=ans[i]/10,ans[i]%=10;
		for(int i=n-1;i;i--) ans[i-1]+=ans[i]%3*10,ans[i]/=3;ans[0]/=3;
		for(int i=n-1,f=ans[n-1];~i;f|=ans[--i]) if(f) printf("%d",ans[i]);
	}
}
```
:::

# TypeC

考虑状压 DP。

逐行 DP 因为有 $3\times 1$ 的方块存在，要记录两行的信息，再乘上转移时枚举的一行，时间复杂度为 $\mathcal O(n8^m)$，过不去。

考虑轮廓线 DP，注意不放格子的情况也要转移。

对于不可放格的位置，在转移时将其设为被覆盖即可，时间复杂度 $\mathcal O(nm4^m)$。

代码中是这样标号的：

![](https://cdn.luogu.com.cn/upload/image_hosting/sshhvp0i.png)

在实现上可以使用哈希表来只枚举合法的方案以减小常数。

但 C++ 自带的 `unordered_set` 常数较大，如果你被卡常了可以使用手写哈希。

这里提供一个较快的实现，支持 `insert`、`clear` 和迭代器（即可以使用类似 `for(auto p:s)` 的方式遍历其中的元素）。

:::info[Hash]
```cpp
struct Hash{
    static const int B=10007;
    vector<int>a[B];
    int hash(int x)const{return x%B;}
    void insert(int x){
        int h=hash(x);
        for(int p:a[h]) if(p==x) return;
        a[h].push_back(x);
    }
    void clear(){for(int i=0;i<B;i++) a[i].clear();}
    struct iterator{
        Hash *s;int idx1,idx2;
        int operator*()const{return s->a[idx1][idx2];}
        iterator(Hash *s,int b,int e):s(s),idx1(b),idx2(e){}
        bool operator!=(const iterator& other)const{return idx1^other.idx1||idx2^other.idx2;}
        void operator++(){for(idx2++;idx1<B&&idx2>=s->a[idx1].size();idx1++,idx2=0);}
    };
    iterator begin(){
        for(int i=0;i<B;i++) if(!a[i].empty())
            return iterator(this,i,0);
        return end();
    }
    iterator end(){return iterator(this,B,0);}
}
```
:::

:::info[Code]
```cpp
namespace TypeC{
    #define N 11
    bool Tag[N][N];
    struct Point{int x,y;};
	int n,m,f[1<<N*2],g[1<<N*2];
    vector<Point>d[]={
        {{-1,0},{-2,0}},
        {{0,-1},{0,-2}},
        {{-1,0},{-1,1}},
        {{-1,0},{-1,-1}},
        {{0,-1},{-1,-1}},
        {{0,-1},{-1,0}},
    };
    struct Hash{
        static const int B=10007;
        vector<int>a[B];
        int hash(int x)const{return x%B;}
        void insert(int x){
            int h=hash(x);
            for(int p:a[h]) if(p==x) return;
            a[h].push_back(x);
        }
        void clear(){for(int i=0;i<B;i++) a[i].clear();}
        struct iterator{
            Hash *s;int idx1,idx2;
			int operator*()const{return s->a[idx1][idx2];}
            iterator(Hash *s,int b,int e):s(s),idx1(b),idx2(e){}
            bool operator!=(const iterator& other)const{return idx1^other.idx1||idx2^other.idx2;}
            void operator++(){for(idx2++;idx1<B&&idx2>=s->a[idx1].size();idx1++,idx2=0);}
        };
        iterator begin(){
            for(int i=0;i<B;i++) if(!a[i].empty())
                return iterator(this,i,0);
            return end();
        }
        iterator end(){return iterator(this,B,0);}
    }s,t;
    void solve(){
        t.insert(0);
        n=to_int(S_n),m=to_int(T_m);
        for(int i=1;i<=K;i++)
            Tag[X[i]-1][Y[i]-1]=true;
        for(int i=0;i<n;i++){
            for(int j=0;j<m;j++){
                s=t,t.clear();
                for(auto p:s) g[p]=f[p],f[p]=0;
                for(auto p:s){
                    int v=p&~(1<<j+m);
                    if(Tag[i][j]) v|=1<<j+m;
                    t.insert(v),f[v]=max(f[v],g[p]);
                    if(Tag[i][j]) continue;
                    for(int k=0;k<6;k++){
                        int res=p|1<<j+m;
                        bool flag=true;
                        for(auto v:d[k]){
                            int t=j+v.y;
                            if(t<0||t>=m||-v.x>i){flag=false;break;};
                            if(v.x==-1) flag&=!(p>>t&1),res|=1<<t;
                            else flag&=!(p>>t+m&1),res|=1<<t+m;
                            if(!flag) break;
                        }
                        if(flag) t.insert(res),f[res]=max(f[res],g[p]+1);
                    }
                }
            }
            s=t,t.clear();
            for(auto p:s){
                int v=p>>m|(p&((1<<m)-1))<<m;
                g[v]=f[p],f[p]=0,t.insert(v);
            }
            for(auto p:t) f[p]=g[p],g[p]=0;
        }
        int ans=0;
        for(auto p:t) ans=max(ans,f[p]);
        printf("%d",ans);
    }
}
```
:::

# 代码

各 `namespace` 代码已在上文给出。

```cpp
#include<bits/stdc++.h>
using namespace std;
int K,X[10005],Y[10005];
string S_n,T_m;char Type;
int to_int(string s){
	int res=0;
	for(auto p:s)
		res=(res<<1)+(res<<3)+(p^48);
	return res;
}
namespace TypeA{...}
namespace TypeB{...}
namespace TypeC{...}
int main(){
	cin>>T_m>>S_n,scanf("%d %c",&K,&Type);
	if(Type^'B') for(int i=1;i<=K;i++)
		scanf("%d%d",X+i,Y+i);
	if(Type=='A') TypeA::solve();
	if(Type=='B') TypeB::solve();
	if(Type=='C') TypeC::solve();
	return 0;
}
```
