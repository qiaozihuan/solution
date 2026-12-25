## problem

[P16329 bloom](https://www.luogu.com.cn/problem/P16329)。

近期做到的比较神的一个 DP，而且特殊性质引导很到位。

## sol

读完题发现很困难，先考虑特殊性质怎么做。

容易发现因为 $n=m$ 所以所有 $a_i=1$，我们可以先研究内层问题。

这时两个人一旦碰撞就会消除，可以联想到括号匹配，可以发现假设 $1$ 为左括号，$0$ 为右括号，原题意相当于求所有未匹配的括号的权值之积。

我们知道一个经典结论，一个消除完的括号序列必然形如 ```)))...(((``` 考虑对这个结构 DP。

我们用 DP 维护栈的结构进行匹配，设 $dp_{i,j,k}$ 表示当前决定了第 $i$ 个括号的类型后，栈顶有 $j$ 个左括号，钦定最后栈内保留 $k$ 个左括号时所有方案的权值和。

讨论转移：

若加入一个左括号：

1. 不钦定保留这个括号：$dp_{i,j,k}\overset{+}\gets dp_{i-1,j-1,k}$。
2. 钦定保留这个括号，此时需要 $j=k$，因为前面如果有未钦定的左括号未弹出，则当前括号一定会被弹出：$dp_{i,j,k}\overset{+}\gets dp_{i-1,j-1,k-1}\times p_i$。

若加入一个右括号：

1. 若栈顶存在未钦定的左括号，即 $j \ge k$，可以将其消掉：$dp_{i,j,k}\overset{+}\gets dp_{i-1,j+1,k}$。
2. 否则若栈顶不存在左括号，此时 $j=k=0$，则该括号不会被匹配：$dp_{i,j,k}\overset{+}\gets dp_{i-1,j,k}\times p_i$。

答案即为 $\sum\limits_{i=0}^ndp_{n,i,i}$。

容易发现这个是 $O(n^3)$ 的。

接着考虑 $n\neq m$ 的情况。

我们可以将 $a_i$ 的取值也设计进 DP，因为此时只是相当于有 $a_i$ 个同类括号，依旧可以模拟匹配，设 $dp_{i,x,j,k}$ 表示决定了 $a_i$ 的取值后，序列 $a$ 前 $i$ 个数之和为 $x$，栈顶有 $j$ 个左括号，钦定最后栈内保留 $k$ 个左括号时所有方案的权值和。

转移是类似的，只是需要多枚举 $a_i$ 的取值，然后加入 $a_i$ 个同类括号即可。

具体的：

若加入 $a_i$ 个左括号：

1. 不钦定保留这些括号，此时需要 $j\ge a_i$：$dp_{i,x,j,k}\overset{+}\gets dp_{i-1,x-a_i,j-a_i,k}$。
2. 钦定保留这些括号的几个，因为只要有括号保留都会累计权值，此时需要 $j=k$：对所有 $v\in[1,\min\{a_i,j\}], dp_{i,x,j,k}\overset{+}\gets dp_{i-1,x-a_i,j-a_i,k-v}\times p_i$。

若加入 $a_i$ 个右括号：

1. 若栈顶存在至少 $a_i$ 个未钦定的左括号，即 $j \ge k$，可以将其消掉：$dp_{i,x,j,k}\overset{+}\gets dp_{i-1,x-a_i,j+a_i,k}$。
2. 否则若栈顶左括号不够且没有钦定的左括号，枚举栈顶剩了 $v$ 个左括号，此时 $j=k=0\wedge v < a_i$，则这些括号不会被匹配：$dp_{i,x,0,0}\overset{+}\gets dp_{i-1,x-a_i,v,0}\times p_i$。

答案即为 $\sum\limits_{i=0}^mdp_{n,m,i,i}$。

这个东西直接做是 $O(n^5)$ 的，空间上也过不去，此时考虑优化状态，我们发现我们不在意 $j,k$ 究竟是多少，我们只在意 $j-k$ 的值和 $k$ 是否为 $0$，于是把后两维分别换成 $j-k$ 的值和 $k$ 是否为 $0$，然后滚动数组，就可以做到空间 $O(n^2)$，时间 $O(n^4)$。

注意代码里改变了枚举的变量。

```cpp line-numbers
dp2[pre][0][0][0]=1;
for(int i=1;i<=n;i++){
  memset(dp2[now],0,sizeof(dp2[now]));
  for(int x=0;x<=m;x++){
    for(int y=x+1;y<=m;y++){
      if(a[i]!=0&&y-x!=a[i])	continue;
      for(int j=0;j<=y;j++){
        for(int k=0;k<=1;k++){
          dp2[now][y][j][k]+=dp2[pre][x][j+(y-x)][k];//R1
          if(j==0&&k==0){
            for(int q=0;q<(y-x);q++)	dp2[now][y][0][0]+=dp2[pre][x][q][0]*p[i];//R2
          }
          if(j>=(y-x))	dp2[now][y][j][k]+=dp2[pre][x][j-(y-x)][k];//L1
          if(k==1&&(y-x)>j)	dp2[now][y][j][1]+=(dp2[pre][x][0][0]+dp2[pre][x][0][1])*p[i];//L2
        }
      }
    }
  }
  swap(now,pre);
}
MI ans=dp2[pre][m][0][0]+dp2[pre][m][0][1];
cout<<ans<<"\n";
```

我们发现这个 DP 可以预处理和，转移 ```R1``` 的第二维和第三维的和为定值 $j+y$，转移 ```R2``` 的第二维和第三维的和小于定值 $y$，转移 ```L1``` 的第二维和第三维的差为定值 $y-j$，转移 ```L2``` 的第二维的值 $x<y-j$。

所以设 $S1_{s,j,k}=\sum\limits_{i=0}^j dp_{pre,i,s-i,k},S2_{d,j,k}=\sum\limits_{i=d}^j dp_{pre,i,i-d,k},S3_{j}=\sum\limits_{i=0}^j dp_{pre,i,0,0}+dp_{pre,i,0,1}$，这些都可以方便的维护，转移时考虑 $x$ 的取值范围，用这个辅助计算即可。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int>
#define PLI pair<ll,int>
#define PIL pair<int,ll>
#define PLL pair<ll,ll>
#define fi first
#define se second
#define YES() cout<<"YES\n",0
#define NO() cout<<"NO\n",0
#define Yes() cout<<"Yes\n",0
#define No() cout<<"No\n",0
#define popc(x) __builtin_popcount(x)
using ll=long long;
using uint=unsigned int;
using ull=unsigned long long;
using lb=long double;
const int N=505,mod=998244353;
template<int mod> struct Modint{
	int val;
	static int norm(const int& x){return x<0?x+mod:x; }
	Modint(ll x=0){val=norm(x%mod);}
	Modint inv() const {
		assert(val);
		int a=val,b=mod,u=1,v=0,t;
		while(b>0)	t=a/b,swap(a-=t*b,b),swap(u-=t*v,v);
		assert(a==1);
		return Modint(u);
	}
	friend Modint operator+(Modint x,Modint y){return Modint(x.val+y.val);}
	friend Modint operator-(Modint x,Modint y){return Modint(x.val-y.val);}
	friend Modint operator*(Modint x,Modint y){return Modint(1ll*x.val*y.val);}
	friend Modint operator/(Modint x,Modint y){return Modint(1ll*x.val*y.inv().val);}
	void operator+=(Modint y){*this=*this+ y;}
	void operator-=(Modint y){*this=*this-y;}
	void operator*=(Modint y){*this=*this*y;}
	void operator/=(Modint y){*this=*this/y;}
	bool operator==(Modint y){return val==y.val;}
	bool operator==(ll y){return val==Modint(y);}
	Modint operator=(ll x){return val=norm(x%mod);}
	friend istream& operator>>(istream& in,Modint& x){
		ll tmp;
		return in>>tmp,x=tmp,in;
	}
	friend ostream& operator<<(ostream& out,Modint x){return out<<x.val;}
};
#define MI Modint<mod>
int n,m,a[N],now=1,pre=0;
MI dp[2][N][N],p[N];
MI dp2[2][N][N][2],S1[N<<1][N][2],S2[N][N][2],S3[N],S4[N];
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
#ifndef ONLINE_JUDGE
	freopen("data.in","r",stdin);
	freopen("data.out","w",stdout);
#endif
	cin>>n>>m;
	for(int i=1;i<=n;i++)	cin>>a[i];
	for(int i=1;i<=n;i++)	cin>>p[i];
	dp2[pre][0][0][0]=1;
	for(int i=1;i<=n;i++){
		memset(dp2[now],0,sizeof(dp2[now]));
		if(a[i]!=0){
			for(int x=0;x<=m;x++){
				int y=x+a[i];
				if(y>m)	break;
				for(int j=0;j<=y;j++){
					for(int k=0;k<=1;k++){
						dp2[now][y][j][k]+=dp2[pre][x][j+(y-x)][k];
						if(j==0&&k==0){
							for(int q=0;q<(y-x);q++)	dp2[now][y][0][0]+=dp2[pre][x][q][0]*p[i];
						}
						if(j>=(y-x))	dp2[now][y][j][k]+=dp2[pre][x][j-(y-x)][k];
						if(k==1&&(y-x)>j)	dp2[now][y][j][1]+=(dp2[pre][x][0][0]+dp2[pre][x][0][1])*p[i];
					}
				}
			}
		}else{
			for(int x=0;x<=m;x++){
				for(int s=x;s<=x*2;s++){
					for(int k=0;k<=1;k++){
						if(x>0)	S1[s][x][k]=S1[s][x-1][k]+dp2[pre][x][s-x][k];
						else	S1[s][x][k]=dp2[pre][x][s-x][k];
					}
				}
			}
			for(int x=0;x<=m;x++){
				for(int d=0;d<=x;d++){
					for(int k=0;k<=1;k++){
						if(x>0)	S2[d][x][k]=S2[d][x-1][k]+dp2[pre][x][x-d][k];
						else	S2[d][x][k]=dp2[pre][x][x-d][k];
					}
				}
			}
			memset(S3,0,sizeof(S3));S3[0]=dp2[pre][0][0][0]+dp2[pre][0][0][1];
			for(int x=1;x<=m;x++)	S3[x]=S3[x-1]+dp2[pre][x][0][0]+dp2[pre][x][0][1];
			for(int y=1;y<=m;y++){
				for(int s=0;s<y;s++)	dp2[now][y][0][0]+=S1[s][s][0]*p[i];
				for(int j=0;j<=y;j++){
					if(y>j)	dp2[now][y][j][1]+=S3[y-j-1]*p[i];//x<y-j
					for(int k=0;k<=1;k++){
						dp2[now][y][j][k]+=S1[j+y][y-1][k];
						dp2[now][y][j][k]+=S2[y-j][y-1][k]
						if(y>j)	dp2[now][y][j][k]-=S2[y-j][y-j-1][k];;//y-j<=x  x in [y-j,y-1]
					}
				}
			}
		}
		swap(now,pre);
	}
	MI ans=dp2[pre][m][0][0]+dp2[pre][m][0][1];
	cout<<ans<<"\n";
}
```
