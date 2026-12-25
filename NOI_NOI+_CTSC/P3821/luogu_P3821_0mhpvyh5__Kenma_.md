# P3821 解题报告

## 前言

CSP 考炸了啊。

开始写水题自我麻痹了。

## 思路分析

首先套一个二分的壳子，二分最小生命值，如果一条边的边权小于当前二分值就可以连边。

问题在于怎样 check。

定长路径是经典矩阵乘法题。考虑使用广义矩阵乘法，$A_{i,j}$ 表示点 $i$ 和点 $j$ 的连通性，发现转移具有结合律，可以直接矩阵快速幂优化。具体转移可以参考代码。

考虑怎样处理在某些时刻某些点不能走的问题。

发现怪物游走的周期至多为 $12$，考虑将这 $12$ 个邻接矩阵都处理出来，然后整周期使用矩阵快速幂，零散部分直接乘。

发现做完了。总体复杂度 $O(n^3\log k\log v)$。

有一些细节。

## 代码实现

细节：

1. 时刻从 $0$ 开始；

2. 在给初始的 $12$ 个矩阵赋值时，注意只删去别的点到有怪物的点的边，不删除有怪物的点到别的点的边；

3. 输出无解要带引号。

```cpp

#include<bits/stdc++.h>
#define int long long
using namespace std;
const int inf=2e9+1;
int n,m,s,t,k,x,y,ans,a,num[1255],p[1255][5],h[51][51];
struct node{
	bool h[51][51];
	node(){
		memset(h,0,sizeof(h));
	}
	node operator *(const node &a)const{
		node ans;
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				for(int t=1;t<=n;t++){
					ans.h[i][j]|=h[i][t]&a.h[t][j];
				}
			}
		}
		return ans;
	}
}b[14],c;
node binpow(node a,int b){
	if(b==0) return c;
	node res=binpow(a,b/2);
	if(b&1) return (res*res)*a;
	else return res*res; 
}
bool check(int mid){
	memset(b,0,sizeof(b));
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(h[i][j]<=mid) b[0].h[i][j]=1;
		}
	}
	for(int i=1;i<=12;i++){
		b[i]=b[0];
	}
	for(int i=1;i<=a;i++){
		for(int j=1;j<=12;j++){
			for(int k=1;k<=n;k++){
				b[j].h[k][p[i][j%num[i]+1]]=0;
			}
		}
	}
	b[13]=c;
	for(int i=1;i<=12;i++){
		b[13]=b[13]*b[i];
	}
	b[13]=binpow(b[13],k/12);
	for(int i=1;i<=k%12;i++){
		b[13]=b[13]*b[i];
	}
	return b[13].h[s][t];
}
int find(int l,int r){
	if(l==r) return l;
	int mid=(l+r)>>1;
	if(check(mid)) return find(l,mid);
	else return find(mid+1,r); 
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m>>s>>t>>k;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			h[i][j]=inf;
		}
	}
	for(int i=1;i<=n;i++){
		c.h[i][i]=1;
	}
	for(int i=1;i<=m;i++){
		cin>>x>>y;
		cin>>h[x][y];
		h[y][x]=h[x][y];
	}
	cin>>a;
	for(int i=1;i<=a;i++){
		cin>>num[i];
		for(int j=1;j<=num[i];j++){
			cin>>p[i][j]; 
		} 
	}
	ans=find(1,inf);
	if(ans==inf) cout<<"'IMP0SSBLE!!'";
	else cout<<ans;
	return 0; 
}

```

## 后记

要是 T3 放这个，是不是我能考的好一点？

NOIP2024 祝好。
