## 思路

首先可以想到，最后的 $p_i$ 一定是 $c_i$ 中的一个。然后本题涉及到区间，可以想到用区间 dp 解决。

第一步，先设计状态。先想到设 $f_{l,r}$ 表示区间 $[l,r]$ 的答案。但是这样有一个问题，我们需要知道这个区间中最小的 $c_i$。所以设 $f_{l,r,k}$ 表示区间 $[l,r]$，最小值为 $k$ 的答案。

第二步，考虑转移。显然有 $f_{l,r,k}=\max(f_{l,r,k},f_{l,pos,x}+f_{pos+1,r,y}+c_k\times cnt_{pos})$。其中，$pos$ 是我们枚举的最小值 $k$ 所在位置。根据状态，可以知道 $x,y\ge k$。$cnt_{pos}$ 表示的则是所有满足 $l\le a_i\le pos\le b_i\le r$ 的区间数。这个东西可以预处理出来。整个转移过程是 $O(n^3m)$ 的。

第三步，如何输出方案。我们可以记录以下几个值。$p_{l,r,k}$ 表示 $f_{l,r,k}$ 取到最优解时最小值的位置。$id_{l,r,k}$ 表示 $f_{l,r,l}(l\ge k)$ 的最大值的 $l$。这样就可以方便地输出方案。

最后需要注意，最小值的位置可以在区间左右端点上。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=55;
const int M=4e3+5;
int n,m;
int a[M],b[M],c[M],cc[M],s;
int f[N][N][M],cnt[N][N],p[N][N][M],id[N][N][M],lst[N],ans;//f区间l~r,min=k 
int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
void solve(int l,int r,int k){
	if(l>r)return;
	int pos=p[l][r][id[l][r][k]];
	lst[pos]=cc[id[l][r][k]];
	//cout<<l<<" "<<r<<" "<<pos<<" "<<k<<endl;
	solve(l,pos-1,id[l][r][k]);
	solve(pos+1,r,id[l][r][k]);
}
signed main(){
	freopen("data.txt","r",stdin);
	n=read();m=read();
	for(int i=1;i<=m;i++){
		a[i]=read();b[i]=read();c[i]=read();cc[i]=c[i];
	}
	sort(cc+1,cc+1+m);
	s=unique(cc+1,cc+1+m)-cc-1;
	for(int i=1;i<=m;i++){
		c[i]=lower_bound(cc+1,cc+1+s,c[i])-cc;//cout<<c[i]<<endl;
	}
	for(int k=s;k>=1;k--){
		for(int i=1;i<=m;i++){
			if(c[i]==k){
				for(int l=1;l<=a[i];l++){
					for(int r=b[i];r<=n;r++)cnt[l][r]++;
				}
			} 
		}
		for(int len=1;len<=n;len++){
			for(int l=1;l<=n;l++){
				int r=l+len-1;if(r>n)break;
				int nowmx=0;
				for(int pos=l;pos<=r;pos++){
					int ccc=cnt[l][r]-cnt[l][pos-1]-cnt[pos+1][r];
					int noww=f[l][pos-1][k]+f[pos+1][r][k]+ccc*cc[k];
					if(noww>=nowmx){
						nowmx=noww;
						p[l][r][k]=pos;//断点在哪 
					}
				}
				if(nowmx>=f[l][r][k+1]){
					f[l][r][k]=nowmx;id[l][r][k]=k;
				}
				else{
					f[l][r][k]=f[l][r][k+1];
					id[l][r][k]=id[l][r][k+1];
				}
			}
		}
	} 
	cout<<f[1][n][1]<<endl;
	solve(1,n,1);
	for(int i=1;i<=n;i++)cout<<lst[i]<<" ";
	return 0;
}

```
