## 题目大意
给定一个字符串 $T$，其中有些位置上是通配符。同时给定 $m$ 个字符串 $S_i$，每个字符串有个权值 $V_i$。现在你需要为这些通配符填上字母，最大化：

$\sqrt[t]{\prod{V_i^{c_i}}}$。

其中，$c_i$ 表示 $S_i$ 在最终的字符串中出现的次数，$t=\sum c_i$。

## 题目分析

这个值简直无法快速求出，但它又是乘又是开方，而且只用比大小，这无非是把对数怼到了我们的脸上。

所以我们对其取个对数，式子很容易变成 $\frac{\sum c_iV_i}{t}$。

这样我们就很容易想出一个动态规划的设计。

建立出 $S_i$ 的 AC 自动机，然后在上面跑 dp。

观察到，化简后的式子就是在取算术平均值。朴素的 dp 需要记录取的数的个数，复杂度无法接受。但如果平均数确定，则每个数减去平均数，就能巧妙的消除个数的影响。而这题显然可以二分答案再跑 dp，复杂度 $O(Σns\log V)$。~~精度随缘。~~ 记得记录一下从哪转移来的！

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L x<<1
#define R x<<1|1
#define mid (l+r>>1)
#define lc L,l,mid
#define rc R,mid+1,r
#define Root 1,1,n
#define OK l>=Ll&&r<=Rr
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define pb push_back
#define ull unsigned ll
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned int 
inline ll read(){ll s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57) s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
const int N =1.5e3+5,M=1e6+5,inf=2147000000;
const ll llf=1e18;
const double eps=1e-6,dof=1e9;
using namespace std;
int n,m,cnt;double a[N];
string t;
string s;
string ans;
struct node{
	int son[10],fail;
	double k;
	int siz;
}trie[N];
inline void insert(string s,int id){
	int len=s.length(),now=0;
	rep(i,0,len-1){
		int k=s[i]-'0';
		if(!trie[now].son[k])trie[now].son[k]=++cnt;
		now=trie[now].son[k];
	}
	trie[now].k+=a[id],trie[now].siz++;
}
inline void getfail(){
	queue<int>q;
	rep(i,0,9)if(trie[0].son[i])q.push(trie[0].son[i]);
	while(!q.empty()){
		int x=q.front();q.pop();
		trie[x].siz+=trie[trie[x].fail].siz;
		trie[x].k+=trie[trie[x].fail].k;
		rep(i,0,9)if(trie[x].son[i])trie[trie[x].son[i]].fail=trie[trie[x].fail].son[i],q.push(trie[x].son[i]);
		else trie[x].son[i]=trie[trie[x].fail].son[i];	
	}
}
double dp[N][N];//前 i 个在 AC自动机的j 位置 
int fr[N][N],ty[N][N];
inline bool check(double x){
	double del=x;
	rep(i,0,n)rep(j,0,cnt)dp[i][j]=-dof,fr[i][j]=ty[i][j]=-1;
	dp[0][0]=0;
	rep(i,1,n){
		int Ll=0,Rr=9;
		if(t[i-1]!='.')Ll=Rr=t[i-1]-'0';
		rep(x,0,cnt){
			if(dp[i-1][x]<=-dof)continue;
			rep(j,Ll,Rr){
				int y=trie[x].son[j];
				if(dp[i-1][x]+trie[y].k-(double)trie[y].siz*del>dp[i][y])dp[i][y]=dp[i-1][x]+trie[y].k-(double)trie[y].siz*del,fr[i][y]=x,ty[i][y]=j;
			}
		}
	}
	rep(i,0,cnt){
		if(dp[n][i]>eps){
			int now=i;
			per(j,n,1){
				ans[j-1]=ty[j][now]+'0';
				now=fr[j][now];
			}
			return 1;
		}
	}
	return 0;
}
string out;
int main(){
	n=read(),m=read();
	cin >>t;ans=t;
	double l=0,r=0;
	rep(i,1,m)cin >>s,a[i]=log(read()),r=max(r,a[i]),insert(s,i); 
	getfail();
	rep(o,0,40){
		double Mid=(l+r)*0.5;
		if(check(Mid))l=Mid,out=ans;
		else r=Mid;
	}
	cout <<out;
	return 0;
}
```
