### Preface
比较好的倍增练习题吧。  
### Problem  
农民约翰有 $N
(2 \le N \le 2 \cdot 10^5)$ 台拖拉机，其中第 $i$ 台拖拉机只能在序列 $[l_i,r_i]$ 内使用。拖拉机有左端点 $l_1<l_2<\cdots <l_N$ 和右端点 $r_1<r_2< \cdots <r_N$. 有一些拖拉机是特别的。

如果 $[l_i,r_i]$ 和 $[l_j,r_j]$ 相交，则两台拖拉机 $i$ 和 $j$ 是相邻的。 约翰可以从一辆拖拉机转移到任何相邻的拖拉机上。两台拖拉机 $a$ 和 $b$ 之间的路径由一个传输序列组成，这样序列中的第一个拖拉机是 $a$，序列中的最后一个拖拉机是 $b$，并且序列中的每两个连续的拖拉机相邻。 保证拖拉机 $1$ 和 拖拉机 $N$ 之间有一条路径。路径的长度是转移的数量（或等价地，其中拖拉机的数量减去 $1$）。

给定 $Q (1 \le Q \le 2 \cdot 10^5)$ 组询问，每次给定 $a$ 和 $b (1 \le a<b \le N)$。 对于每组询问，你需要回答两个问题：

 - $a$ 到 $b$ 的最短路径。
 - 在保证传送次数的最少的情况下，有多少个特殊拖拉机的区间可能被某条最短路经过。
### Solution  
我们先考虑第一问怎么做，题目给了区间的一个严格递增的限制（即右端点更大的区间左端点同样更大），所以我们可以从给定的左端点尽可能往右跳，越远越好直到抵达终点，这部分暴力做的话是 $O(nq)$ 的，可以使用稀疏表做到 $O(q\log n)$。  

然后让我们考虑第二问怎么做，朴素地，一个特殊点 $x$ 能被包含在一个询问 $(a,b)$ 里当且仅当：  
$$dis(a,b)=dis(a,x)+dis(x,b)$$  
$dis(x,y)$ 为从区间 $x$ 到 $y$ 的最低步数。  
那么如果我们的特殊点个数为 $k$，我们这样暴力检查的复杂度为 $O(qk\log n)$，可以通过前七个测试点。  

你重新观察这个求最短路的方式，你发现对于第 $i$ 步，满足条件（即第 $i$ 步踩在这个点上且依然在最短路上的点）的点都在一个区间 $[l,r]$ 内，这点由于单调性是显然的，接下来的问题是如何去求解这个区间。  
根据上面那个定义，我们实际上是可以直接通过倍增求出一个步的左右区间的，区间内的统计可以直接开前缀和，但由于步数是 $O(n)$ 的，我们现在也只能做到 $O(nq)$。  

所以我们把区间的贡献的前缀和拆开分别计算，即将 $sum_r-sum_{l-1}$ 的前后项分别计算，绑在各自方向的倍增上，随着倍增增加贡献，那么我们就做完了，复杂度 $O(q\log n)$。  


```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+10;
int n,q,a,b,l[N],r[N],sum[N];
string s,t; 
int nxt[N][21],nval[N][21],pre[N][21],pval[N][21];
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>q>>s>>t;s=" "+s;t=" "+t;
	for(int i=1;i<=n;i++)
		sum[i]=sum[i-1]+(t[i]-'0');
	queue <int> Q;int cnt=0;
	for(int i=1;i<=2*n;i++){
		if(s[i]=='L'){
			Q.push(++cnt);
			l[cnt]=i;
		}else{
			r[Q.front()]=i;
			Q.pop();
		}
	}
	for(int i=n;i>=1;i--){
		if(i==n){
			for(int j=0;j<=20;j++)
				nxt[i][j]=nxt[i+1][j]=n+1;
		}
		else nxt[i][0]=upper_bound(l+1,l+1+n,r[i])-l-1;
		nval[i][0]=sum[i];
		for(int j=1;j<=20;j++){
			nxt[i][j]=nxt[nxt[i][j-1]][j-1];
			nval[i][j]=nval[i][j-1]+nval[nxt[i][j-1]][j-1];
		} 
	}
	for(int i=1;i<=n;i++){
		if(i==1)pre[i][0]=0;
		else pre[i][0]=lower_bound(r+1,r+1+n,l[i])-r;
		pval[i][0]=sum[i-1];
		for(int j=1;j<=20;j++){
			pre[i][j]=pre[pre[i][j-1]][j-1];
			pval[i][j]=pval[i][j-1]+pval[pre[i][j-1]][j-1];
		} 
	}
	//for(int i=1;i<=n;i++)
	//	cout<<l[i]<<" "<<r[i]<<" "<<sum[i]-sum[i-1]<<"\n";
	while(q--){
		cin>>a>>b;
		int cnt=t[a]-'0'+t[b]-'0';
		int now=nxt[a][0];
		int len=2;
		if(now<b){
			for(int i=20;i>=0;i--){
				if(nxt[now][i]<b){
					len+=(1<<i);
					cnt+=nval[now][i];
					now=nxt[now][i];
				}
			}
			len++;cnt+=nval[now][0];
		}
		now=pre[b][0];
		if(now>a){
			for(int i=20;i>=0;i--){
				if(pre[now][i]>a){
					cnt-=pval[now][i];
					now=pre[now][i];
				}
			}
			cnt-=pval[now][0];
		}
		cout<<len-1<<" "<<cnt<<"\n";
	}
	return 0;
}

```
