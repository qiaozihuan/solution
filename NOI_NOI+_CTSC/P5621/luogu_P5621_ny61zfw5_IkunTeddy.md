# 题意
求四维 LIS。

# 题目分析

多维 LIS 偏序问题优先考虑 cdq 优化 dp。

设 $f_i$ 表示以 $i$ 结尾的 LIS 长度。

在递归时，先遍历左边，再用左边的 $f$ 数组更新右边，继续递归右边。最底层用树状数组求解即可。

$$ans=\max\limits_{i=1}^{n}f_i$$

这道题就做完了。

这道题尤其注意 cmp 的写法，最好像我一样写循环比较。

# Code

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
//
const int maxn=1e6+10;
const ll INF=1e18;
int n,N;
int disc[maxn];
ll f[maxn],ans=-INF;
//
ll ft[maxn];
int lowbit(int x){return -x&x;}
void update(int x,ll k){
	for(int i=x;i<=N;i+=lowbit(i))ft[i]=max(ft[i],k);
}
void clear(int x){
	for(int i=x;i<=N;i+=lowbit(i))ft[i]=-INF;
}
ll ask(int x){
	ll res=-INF;
	for(int i=x;i>=1;i-=lowbit(i))res=max(res,ft[i]);
	return res;
}
//
struct node{
	int p[5];
	ll val;
	int id;
	int op[5];
}s[5][maxn];
int now;
bool cmp(node x,node y){
	int k=now;
	for(int i=1;i<=4;i++){
		if(x.p[k]!=y.p[k])return x.p[k]<y.p[k];
		k=((k+1>4)?1:(k+1));
	}
	if(x.op[1]!=y.op[1])return x.op[1]<y.op[1];
	else return x.op[2]<y.op[2];
}
int check(int k,int x,int val){
	return s[k][x].op[1]==val&&s[k][x].op[2]==val;
}
void cdq(int l,int r,int k){
	if(l==r)return ;
	int mid=(l+r)>>1;
	cdq(l,mid,k);
	for(int i=l;i<=r;i++)s[k][i]=s[k-1][i];
	if(k!=3){
		for(int i=l;i<=r;i++)s[k][i].op[k-1]=(i>mid); 
		now=k;
		sort(s[k]+l,s[k]+r+1,cmp);
		cdq(l,r,k+1);
	}else{
		for(int i=l;i<=r;i++)s[k][i].op[k-1]=(i>mid);
		now=k;
		sort(s[k]+l,s[k]+r+1,cmp);
		for(int i=l;i<=r;i++){
			if(check(k,i,0))update(s[k][i].p[k+1],f[s[k][i].id]);
			if(check(k,i,1))f[s[k][i].id]=max(f[s[k][i].id],ask(s[k][i].p[k+1])+s[k][i].val);
		}
		for(int i=l;i<=r;i++)if(check(k,i,0))clear(s[k][i].p[k+1]); 
	}
	cdq(mid+1,r,k);
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=4;j++){
			cin>>s[1][i].p[j];
			disc[++N]=s[1][i].p[j];
		}
		cin>>s[1][i].val;
		s[1][i].id=i;
		f[i]=s[1][i].val;
	}
	sort(disc+1,disc+N+1);
	N=unique(disc+1,disc+N+1)-disc-1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=4;j++){
			s[1][i].p[j]=lower_bound(disc+1,disc+N+1,s[1][i].p[j])-disc;
		}
	}
	for(int i=1;i<=N;i++)ft[i]=-INF;
	now=1;
	sort(s[1]+1,s[1]+n+1,cmp);
	cdq(1,n,2);
	for(int i=1;i<=n;i++)ans=max(ans,f[i]);
	cout<<ans<<'\n';

	return 0;
}
```
