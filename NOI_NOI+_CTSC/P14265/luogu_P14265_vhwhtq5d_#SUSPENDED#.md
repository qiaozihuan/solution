时隔整整一个月 ~~（其实是我懒，一直放着没改）~~，终于过了，这不得来写个题解。

## 题意
题目说的有点绕，建议配合样例理解。

题目给定一个长度为 $n$ 的 01 串，在尽可能少修改的情况下，使其中全 $0$ 和全 $1$ 的子串的个数和小于等于 $k$。

## 思路
看到这道题，我一下子就想到了反悔贪心 ~~（其实是当时刚好在刷反悔贪心专题）~~。

为了减少连续段的数量，我们需要将一段相连的 $0$ 或 $1$ 全部翻转。这样一次操作后，连续段的数量减少了 $2$ 个（首尾段只减少 $1$ 个）。

所以我们可以先初始化，将连续的 $0$ 和 $1$ 合并，假设合并后共有 $m$ 个段。\
接下来分四种情况讨论：
|       |总共需额外删除段数 |最终代价      |
|:-----:|:--------:|:--------:|
|删除首尾  |$(m - k + 1)\div 2$|$\operatorname{solve}(2,m - 1,(m - k + 1)\div 2)$|
|保留首，删除尾|$(m - k)\div 2$|$\operatorname{solve}(3,m - 1,(m - k)\div 2) + a_1$|
|删除首，保留尾|$(m - k)\div 2$|$\operatorname{solve}(2,m - 2,(m - k)\div 2) + a_m$|
|保留首尾  |$(m - k - 1)\div 2$|$\operatorname{solve}(3,m - 2,(m - k - 1)\div 2) + a_1 + a_m$|

$\operatorname{solve}(l,r,k)$ 表示在 $(l,r)$ 的范围内，删除 $k$ 段的最小代价，这个操作就是[P1484 种树](https://www.luogu.com.cn/problem/P1484)。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
int t,n,k,m,a[200005];
int pre[200005],nxt[200005],d[200005];//双向链表，前驱、后继、是否删除 
int ql[200005],qr[200005];//原始段 [ql,qr] 
int tmp[200005],b[200005];//临时标记反转，待删除代价 
string s;
bool r[200005];//是否反转第 i 段子串 
void del(int x){ //合并链表 
	d[x]=1; 
	pre[nxt[x]]=pre[x];
	nxt[pre[x]]=nxt[x];
}
int solve(int l,int r,int g){
	for(int i=l-1;i<=r;i++) tmp[i]=0,d[i]=0;
	if(!g) return 0;
	if(l>r) return 0x3f3f3f3f;
	for(int i=l-1;i<=r;i++){//初始化链表 
		nxt[i]=i+1;
		pre[i+1]=i;
	}
	priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > > q;
	for(int i=l;i<=r;i++){//初始化堆 
		ql[i]=qr[i]=i;
		b[i]=a[i];
		q.push({b[i],i});
	}
	b[l-1]=b[r+1]=0x3f3f3f3f;
	int sum=0,cnt=0;
	while(cnt<g){//删除 g 段 
		pair<int,int> p=q.top(); 
		int x=p.second;
		q.pop();
		if(d[x]) continue;//已删除 
		tmp[ql[x]]^=1;
		tmp[qr[x]+1]^=1;
		b[x]=b[pre[x]]+b[nxt[x]]-b[x];
		if(pre[x]!=l-1) ql[x]=ql[pre[x]],del(pre[x]);
		if(nxt[x]!=r+1) qr[x]=qr[nxt[x]],del(nxt[x]);
		sum+=p.first;
		q.push({b[x],x});
		cnt++;
	}
	for(int i=l;i<=r;i++) tmp[i]^=tmp[i-1];
	return sum;
}
int main(){
	cin >> t;
	while(t--){
		cin >> n >> k >> s;
		for(int i=m=0,j=1;i<n;i++,j++){//合并 
			if(s[i]!=s[i+1]||i==n-1){
				a[++m]=j;
				j=0;
			}
		}
		if(m<=k){
			cout << s << '\n';
			continue;
		}
		for(int i=1;i<=m;i++) r[i]=0;
		k=m-k;
		int ans=0x3f3f3f3f,x;
		x=solve(2,m-1,(k+1)/2);//删除首尾 
		if(x<ans){
			ans=x;
			r[1]=r[m]=0;
			for(int i=2;i<m;i++) r[i]=tmp[i]; 
		}
		x=solve(3,m-1,k/2)+a[1];//保留首，删除尾 
		if(x<ans){
			ans=x;
			r[1]=1;
			r[2]=r[m]=0;
			for(int i=3;i<m;i++) r[i]=tmp[i]; 
		}
		x=solve(2,m-2,k/2)+a[m];//删除首，保留尾
		if(x<ans){
			ans=x;
			r[m]=1;
			r[1]=r[m-1]=0;
			for(int i=2;i<m-1;i++) r[i]=tmp[i]; 
		}
		x=solve(3,m-2,(k-1)/2)+a[1]+a[m];//保留首尾
		if(x<ans){
			ans=x;
			r[1]=r[m]=1;
			r[2]=r[m-1]=0;
			for(int i=3;i<m-1;i++) r[i]=tmp[i];
		}
		string s2=s;
		for(int i=0,j=1;i<n;i++){//构造最终字符串
			s[i]^=r[j];
			if(i==n-1||s2[i]!=s2[i+1]) j++;
		}
		cout << s << '\n';
	}
	return 0;
}
```
:::
