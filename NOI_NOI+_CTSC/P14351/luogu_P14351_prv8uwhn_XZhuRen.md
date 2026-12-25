分三组。

一开始思路是直接二分分治，则分为三组：

$$L\leftrightarrow L,R\leftrightarrow R,L\leftrightarrow R$$

但是发现这样我们能直接区分左部点，右部点，这样一定很优，所以先问 $2n$ 次。

把左部点分三份，先问 $L_1$，问一遍 $R$ 得到 $R_1$，然后问 $L_2$，排除 $R_1$ 后得到 $R_2$，剩下为 $L_3,R_3$。

记 $flag$ 为整体左部点是否在点集内，每次 `Ask(x)` 成功即与上一次询问不变，判定时，`Ask()` 结果异或 $flag$ 即可。

次数为 $T=\frac{7}{3}n\log_3 n+2n$。

```cpp
//#include "minerals.h"
#include <bits/stdc++.h>
#include <random>
using namespace std;
const int N=2e5+5;
int love[N];
int Query(int x);
void Answer(int a,int b);
int Last=0;
random_device rnd;
bool vis[N];
bool Ask(int x){
	int tmp=Query(x)-Last;
	Last+=tmp;
	return bool(tmp==0);
}
void link(int x,int y){
	love[x]=y;
	love[y]=x;
}
void solve(vector<int> Sl,vector<int> Sr,bool fl1){
	if(!Sl.size())return;
	if(Sl.size()==1){
		link(Sl[0],Sr[0]);
		return;
	}
	if(Sl.size()==2){
		Ask(Sl[0]);
		if((fl1^Ask(Sr[0]))){
			link(Sl[0],Sr[0]);
			link(Sl[1],Sr[1]);
		}else{
			link(Sl[1],Sr[0]);
			link(Sl[0],Sr[1]);
		}
		return;
	}
	vector<int>S1l,S2l,S3l,S1r,S2r,S3r;
	int n=Sl.size(),B=(n)/3;
	for(auto x:Sr)vis[x]=0;
	{
		for(int i=0;i<B;i++)
			Ask(Sl[i]),S1l.emplace_back(Sl[i]);
		for(auto x:Sr){
			if(S1r.size()==B)break;
			if((fl1^Ask(x)))
				vis[x]=1,S1r.emplace_back(x);
		}
	}
	{
		for(int i=B;i<B*2;i++)
			Ask(Sl[i]),S2l.emplace_back(Sl[i]);
		for(auto x:Sr){
			if(vis[x])continue;
			if(S2r.size()==B){
				S3r.emplace_back(x);
				continue;
			}
			if(S3r.size()==n-2*B){
				S2r.emplace_back(x);
				continue;
			}
			if((fl1^Ask(x)))S2r.emplace_back(x);
			else S3r.emplace_back(x);
		}
	}
	for(int i=B*2;i<n;i++)S3l.emplace_back(Sl[i]);
	solve(S1l,S1r,fl1^1),solve(S2l,S2r,fl1^1),solve(S3l,S3r,fl1);
}
void Solve(int NN){
	int n=NN,m=NN<<1;
	vector<int>Sl,Sr;
	for(int i=1;i<=m;i++){
		if(Ask(i))Sl.emplace_back(i);
		else Sr.emplace_back(i);
	}
	solve(Sl,Sr,1);
	for(int i=1;i<=m;i++)
		if(love[i]>i)Answer(i,love[i]);
}
``
