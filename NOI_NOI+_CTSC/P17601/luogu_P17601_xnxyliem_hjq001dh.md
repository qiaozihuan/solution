# 题解：P17601 「RiOI-8」蓮見 レイア

考场-18，考完花了两天，又交了 74 发才卡线通过。

## 题目大意
~~没法更简洁了！~~

给定平面上的 $n$ 个点 $P_i=(x_i,y_i)$。

定义一个点的&zwnj;**有序**&zwnj;五元组 $(A,B,C,D,E)$ 是简易长矛，当且仅当：

- $A、B、C、D、E$ 互不相同。
- $\angle ABC、\angle BCD、\angle CDE$ 均大于 $\frac{\pi}{2}$。

对于 $i=1,2,\cdots,n$，请求出：满足 $A=P_i$ 的简易长矛数量。

## $O(n^5)$
不用说了。代码也不用了。

## $O(n^4)$、$O(n^3)$
先不看“A、B、C、D、E 互不相同”这个条件。

如果满足后面的规则，很显然能满足 $A \neq B$，$A \neq C$，$B \neq C$，$A \neq D$（如果 $A=D$，则构成一个有两个钝角的三角形，这是不可能的）。

因此只有可能是多算了 $A=E$ 的情况。

### 怎么求不看“A、B、C、D、E 互不相同”这个条件的种数？
枚举 $C、D、E$。`c[C][D]++`。表示 $C、D$ 为这个值时的种类个数。

枚举 $B、C、D$。`b[B][C]+=c[C][D]`。

枚举 $A、B、C$。`a[A][B]+=b[B][C]`。

~~其实就是 DP，但考场上就是这么写的。~~
这样就能 $O(n^3)$ 枚举。（不优化还会 TLE）

::::info[Code]
注意这样是 WA
```
#include<bits/stdc++.h>
#define N 3005
#define mod 1000000007
#define LL long long
using namespace std;
LL x[N],y[N];
bool z(int a,int b,int c){
	if((x[b]-x[a])*(x[b]-x[c])+(y[b]-y[a])*(y[b]-y[c])<0)return 1;
	return 0;
}
LL c[N][N],ans[N];
//C D
LL b[N][N];
//B C
LL a[N][N];
//A B
vector<int> v[N];
signed main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>x[i]>>y[i];
	}
	for(int C=1;C<=n;C++){
		for(int D=1;D<=n;D++){
			for(int E=1;E<=n;E++){
				if(z(C,D,E))c[C][D]++;
			}
		}
	}
	for(int B=1;B<=n;B++){
		for(int C=1;C<=n;C++){
			for(int D=1;D<=n;D++){
				if(z(B,C,D))b[B][C]+=c[C][D];
			}
		}
	}
	for(int A=1;A<=n;A++){
		for(int B=1;B<=n;B++){
			for(int C=1;C<=n;C++){
				if(z(A,B,C))a[A][B]+=b[B][C];
			}
			ans[A]+=a[A][B];
		}
	}
	for(int i=1;i<=n;i++)cout<<ans[i]<<"\n";
	return 0;	
}


```
::::
#### 前半部分可以优化：

因为每一次都要对每三个量判断，可以先判断完后再在钝角进行计算。

可以简单地证明至少快 $3$ 倍，因为每 $3$ 个点组成的三角形最多一个钝角，原来要算 $3$ 遍，现在只用算 $1$ 遍。

这段优化后的代码可以在 2.15 秒内跑完。
::::info[2.15s]
```
  vector<int> v[N];
	for(int C=1;C<=n;C++){
		for(int D=1;D<=n;D++){
			if(C==D)continue;
			for(int E=1;E<=n;E++){
				if(z(C,D,E)){
					v[C][D].push_back(E);
					c[C][D]++;
				}
			}
		}
	}
	for(int B=1;B<=n;B++){
		for(int C=1;C<=n;C++){
			if(B==C)continue;
			for(int i=0;i<v[B][C].size();i++){
				int D=v[B][C][i];
				b[B][C]+=c[C][D];
			}
		}
	}
	for(int A=1;A<=n;A++){
		for(int B=1;B<=n;B++){
			if(A==B)continue;
			for(int i=0;i<v[A][B].size();i++){
				int C=v[A][B][i];
				a[A][B]+=b[B][C];
			}
			ans[A]+=a[A][B];
		}
	}
```

::::
### 怎么求 $A=E$ 的情况

#### $O(n^4)$
直接枚举就不用说了。
不过可用一个优化，与接下来讲正解相关。
先枚举 $A、C$，然后 $B$ 和 $D$ 是对称的，我们把合法的 $B、D$ 找出来后再判断 $\angle BCD$ 的条件。

::::info[直接上稍微优化的代码]
注意这里的 `v` 与前面的 `v` &zwnj;**不同**&zwnj;。
```
	for(int A=1;A<=n;A++){
		for(int B=1;B<=n;B++){
			for(int C=1;C<=n;C++){
				if(z(A,B,C))v[C].push_back(B);
			}
		}
		for(int C=1;C<=n;C++){
			for(int B=0;B<v[C].size();B++){
				for(int D=B+1;D<v[C].size();D++){
					if(z(v[C][B],C,v[C][D])){
						ans[A]-=2;
					}
				}
			}
			v[C].clear();
		}
	}
```

::::


#### $O(\frac{n^4}{w})$
预处理，用 `m[A][C]` 表示 $\angle ABC>\frac{\pi}{2}$ 的 $B$ 的合法情况。

用 `d[A][B]` 表示 $\angle ABC>\frac{\pi}{2}$ 的 $C$ 的合法情况。

枚举 $A、C、D$。
$B$ 要满足 $\angle ABC>\frac{\pi}{2}$ 和 $\angle BCD>\frac{\pi}{2}$，就是 `d[D][C]&m[A][C]`。
::::info[Code]
```
//预处理
	for(int C=1;C<=n;C++){
		for(int D=1;D<=n;D++){
			if(C==D)continue;
			for(int E=1;E<=n;E++){
				if(z(C,D,E)){
					d[C][D].set(E);
					m[C][E].set(D);
				}
			}
		}
	}
//求值
	for(int C=1;C<=n;C++){
		for(int D=1;D<=n;D++){
			for(int i=0;i<v[C][D].size();i++){
				int A=v[C][D][i];
				ans[A]-=(d[D][C]&m[A][C]).count();
			}
		}
	}
```
::::
#### $O(n^3\log n)$
先枚举 $A、C$，然后 $B$ 和 $D$ 是对称的，我们把合法的 $B、D$ 找出来后再判断 $\angle BCD$ 的条件。

其实不用再枚举 $B、D$。
排序后双指针就好了。（我就是一直以为只能做到这，而且没有上面的快。已经与正解非常接近，就不写代码了。）

#### $O(n^3)$
不需要每次都排序。
在 $C$ 固定时，排序结果是相同的，因此不需要每次排序。

这段极限优化的代码总耗时 3.99 秒，其中前半部分 2.15 秒，后半部分 1.88 秒。
::::info[3.99s(2.15s+1.88s)极限]
```
#include<bits/stdc++.h>
#define N 805
#define mod 1000000007
#define LL long long
using namespace std;
LL x[N],y[N];
inline bool z(int a,int b,int c){
	return (x[b]-x[a])*(x[b]-x[c])+(y[b]-y[a])*(y[b]-y[c])<0;
}
int c[N][N];
int b[N][N];
LL a[N][N],ans[N];
vector<short> v[N][N];
int jd;
short node[N*2];
inline int Q(int w){
	LL X=x[w]-x[jd],Y=y[w]-y[jd];
	if(X>=0&&Y>0)return 1;
	if(X>0)return 2;
	if(Y<=0)return 3;
	return 4;
}
inline bool cmp(int l,int r){
	if(Q(l)!=Q(r))return Q(l)<Q(r);
	return (y[l]-y[jd])*1LL*(x[r]-x[jd])>(y[r]-y[jd])*1LL*(x[l]-x[jd]);
}
short q[N*2];
signed main(){
//	freopen("data.in","r",stdin);
	int n;
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%lld%lld",&x[i],&y[i]);
	}
	for(int D=1;D<=n;D++){
		for(int C=1;C<=n;C++){
			if(C==D)continue;
			for(int E=1;E<=n;E++){
				if(z(C,D,E)){
					v[C][D].push_back(E);
					c[C][D]++;
				}
			}
		}
	}
	for(int B=1;B<=n;B++){
		for(int C=1;C<=n;C++){
			if(B==C)continue;
			for(int i=0;i<v[B][C].size();i++){
				int D=v[B][C][i];
				b[B][C]+=c[C][D];
			}
		}
	}
	for(int A=1;A<=n;A++){
		for(int B=1;B<=n;B++){
			if(A==B)continue;
			for(int i=0;i<v[A][B].size();i++){
				int C=v[A][B][i];
				a[A][B]+=b[B][C];
			}
			ans[A]+=a[A][B];
		}
	}
	for(int C=1;C<=n;C++){
		jd=C;
		for(int i=1;i<=n;i++)node[i]=i;
		swap(node[C],node[1]);
		sort(node+2,node+1+n,cmp);
		for(int i=2;i<=n;i++)node[i+n-1]=node[i];
		for(int A=1;A<=n;A++){
			if(A==C)continue;
			int cnt=0;
			for(int i=2;i<=n;i++){
				if(z(A,node[i],C)){
					q[++cnt]=node[i];
				}
			}
			for(int i=1;i<=cnt;i++){
				q[i+cnt]=q[i];
			}
			int ks=0;
			if(y[A]>y[C]){
				for(int i=1;i<=cnt;i++){
					if(Q(q[i])>=3){
						ks=i;
						break;
					}
					if(ks==0)ks=i;
				}				
			}else{
				ks=1;
			}		
			if(!ks)continue;
			int D=ks+1,m=cnt;
			for(int B=ks;B<=ks+m-1;B++){
				while((!z(q[B],C,q[D]))&&D<=ks+m-1){
					cnt--;
					D++;
				}			
				if(D>ks+m-1)break;
				ans[A]-=(cnt-1)*2;
			}
		}
	}
	for(int i=1;i<=n;i++){
		printf("%lld\n",ans[i]);
	}
	return 0;	
}

```
::::
第一次写紫题题解，长度很长，有哪里写错的请见谅！
