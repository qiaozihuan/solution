# 题目分析

题意就是求三维 LIS。偏序问题考虑 cdq 分治求解。

设 $f_i$ 表示以 $i$ 结尾的 LIS 长度。

在递归时，先遍历左边，再用左边的 $f$ 数组更新右边，继续递归右边。

更新时，排序+值域树状数组即可，所以需要离散化。

非常简单就切掉了。

# Code

```cpp
#include<bits/stdc++.h>
using namespace std;
//
const int maxn=3e5+10;
int n,ans,N;
int disc[maxn];
int f[maxn];
//
int ft[maxn];
int lowbit(int x){return -x&x;}
void update(int x,int k,int op){
	for(int i=x;i<=N;i+=lowbit(i)){
		if(op==0)ft[i]=k;
		else ft[i]=max(ft[i],k);
	}
}
int ask(int x){
	int res=0;
	for(int i=x;i>=1;i-=lowbit(i))res=max(res,ft[i]);
	return res;
}
//
struct node{
	int l,s,w,a,id;
}s[maxn];
bool cmp1(node x,node y){
	if(x.l==y.l){
		return x.a<=y.s;
	}else{
		return x.l<y.l;
	}
}
bool cmp2(node x,node y){return x.s<y.s;}
bool cmp3(node x,node y){return x.a<y.a;}
void cdq(int l,int r){
	if(l==r)return ;
	int mid=(l+r)>>1;
	cdq(l,mid);
	sort(s+l,s+mid+1,cmp3);
	sort(s+mid+1,s+r+1,cmp2);
	int pl=l,pr=mid+1;
	for(;pr<=r;pr++){
		while(pl<=mid&&s[pl].a<=s[pr].s){
			update(s[pl].w,f[s[pl].id],1);
			pl++;
		}
		f[s[pr].id]=max(f[s[pr].id],ask(s[pr].a)+1);
	}
	for(int i=l;i<=pl;i++)update(s[i].w,0,0);
	sort(s+l,s+r+1,cmp1);
	cdq(mid+1,r);
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		f[i]=1;
		cin>>s[i].l>>s[i].s>>s[i].w>>s[i].a;
		disc[++N]=s[i].s;
		disc[++N]=s[i].w;
		disc[++N]=s[i].a;
		s[i].id=i;
	}
	sort(disc+1,disc+N+1);
	N=unique(disc+1,disc+N+1)-disc-1;
	for(int i=1;i<=n;i++){
		s[i].s=lower_bound(disc+1,disc+N+1,s[i].s)-disc;
		s[i].w=lower_bound(disc+1,disc+N+1,s[i].w)-disc;
		s[i].a=lower_bound(disc+1,disc+N+1,s[i].a)-disc;
	}
	sort(s+1,s+n+1,cmp1);
	cdq(1,n);
	for(int i=1;i<=n;i++)ans=max(ans,f[i]);
	cout<<ans<<'\n';

	return 0;
}

```
