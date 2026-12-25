考虑 DP。

自然地设 $f_{i,j}$ 表示第 $i$ 个测试点之前划分了 $j$ 段的最小得分，于是有朴素方程：
$$$ f_{i,j}=\min_{k=0}^{i-1} \{f_{k,j-1}+Val(k+1,i) \}$$$

其中 $Val(l,r)$ 表示将区间 $[l,r]$ 划分为一个子任务的得分，直接暴力枚举复杂度是 $O(T^2S)$ 的。

考虑优化，改写一下式子：
$$$ f_{i,j}=\min_{k=0}^{i-1} \{f_{k,j-1}+p(pre_i-pre_k) \} $$$

其中 $p$ 是区间 $[k+1,i]$ 中通过了所有测试点的人数，$pre_i$ 表示前 $i$ 个测试点的得分之和，我们发现最多只有 $50$ 个人，我们就可以用每一段整体去转移，相当于每一段求一个区间最值，如果写线段树的话时间复杂度是 $O(TNS\log T)$ 的。

但常数过大可能无法通过，我们发现每次添加一个元素时，每一个表示连续段的指针只会往后挪，相当于滑动窗口，单调队列维护即可，时间复杂度 $O(NTS)$。

# Code


```cpp
#include <bits/stdc++.h>
#define ls (i<<1)
#define rs (i<<1|1)
using namespace std;
inline int read(){
	int ans=0,w=1;
	char ch=getchar();
	while(ch<48||ch>57){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(ch>=48&&ch<=57){
		ans=(ans<<1)+(ans<<3)+ch-48;
		ch=getchar();
	}
	return w*ans;
}
int n,t,s;
int p[20005];
int a[55][20005];
int f[20005][55];
int pre[20005];
set<pair<int,int> >S;
int lst[55];
struct Segment_tree{
	int que[20005];
	int id[20005];
	int l,r;
	int ql,qr;
	void build(){
		memset(que,0,sizeof que);
		memset(id,0,sizeof id);
		l=0,r=-1;
		ql=0,qr=-1;
	}
	int ask(int ll,int rr,int j,int tol){
		while(qr<rr){
			++qr;
			int val=f[qr][j]-tol*pre[qr];
			while(r>=l&&que[r]>=val)--r;
			que[++r]=val,id[r]=qr;
		}
		ql=ll;
		while(id[l]<ql)++l;
		// cout<<"*** "<<ll<<' '<<rr<<' '<<l<<' '<<r<<' '<<que[l]<<"\n";
		if(l>r)return 2e9;

		else return que[l];
	}
}T[55];
void find(int i,int j){
	auto it=S.end();
	int lst=i,tol=n;
	do{
		--it;
		// cout<<i<<' '<<j<<' '<<it->first<<' '<<it->second<<' '<<tol<<' '<<lst<<' '<<pre[i]<<' '<<T[tol].ask(it->first,lst-1,j-1,tol)<<'\n';
		if(it->first!=lst){
			f[i][j]=min(f[i][j],tol*pre[i]+T[tol].ask(it->first,lst-1,j-1,tol));
		}
		--tol,lst=it->first;
	}while(it!=S.begin());
	// cout<<"*** "<<f[i][j]<<"\n";
}
char ch[20005];
signed main(){
	n=read(),t=read(),s=read();
	for(int i=1;i<=t;i++)p[i]=read(),pre[i]=pre[i-1]+p[i];
	for(int i=1;i<=n;i++){
		scanf("%s",ch+1);
		for(int j=1;j<=t;j++){
			a[i][j]=ch[j]-'0';
		}
	}
	for(int i=0;i<=n;i++){
		S.insert({0,i});
		T[i].build();
	}
	memset(f,0x3f,sizeof f);
	f[0][0]=0;
	for(int j=1;j<=s;j++){
		
		for(int i=1;i<=t;i++){
			for(int k=1;k<=n;k++){
				if(a[k][i]==0){
					S.erase({lst[k],k});
					lst[k]=i;
					S.insert({lst[k],k});
				}
			}
			find(i,j);
		}
		S.clear();
		for(int i=0;i<=n;i++){
			// cout<<i<<' '<<lst[i]<<'\n';
			lst[i]=0;
			S.insert({0,i});
			T[i].build();
		}
	}
	for(int i=1;i<=s;i++){
		cout<<f[t][i]<<'\n';
	}
	return 0;
}
/*
很容易列出方程 f[i][j]=min{f[k][j-1]+p*(pre[i]-pre[k])}
具体p我们不知道是多少，考虑每个人的最近一次wa的时刻，排个序用区间最值更新就行了
滑动窗口->单调队列
*/
/*
2 3 3
4 3 5
101
110
*/
```
