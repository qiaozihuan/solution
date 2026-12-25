## 1. Description

有 $n$ 个球排成一行，每一个球有一个颜色，每一次可以从最左边或最右边取出一个球放进杯子里。

如果放置后杯子中有相邻的同色球，那么这两个球就会消失。

求取出所有球后最少剩余几个球，以及在此前提下，杯子的最小大小。

## 2. Solution

显然考虑使用将最少剩余数作为第一关键字，最小大小作为第二关键字直接进行区间 DP。

状态似乎显然，考虑 $f_{l,r}$ 表示**从左右两端**取出 $[l,r]$ 这个区间中的所有球后最少剩余的球数，$g_{l,r}$ 表示**从左右两端**取出 $[l,r]$ 这个区间中的所有球后杯子的最小大小。

转移分别考虑取出 $l$ 这个球和 $r$ 这个球即可，这里以取出 $l$ 为例，取出 $r$ 类似。

首先可以直接取出 $l$，不和任何一个球消除，那么 $f_{l,r}=f_{l+1,r}+1,g_{l,r}=g_{l+1,r}+1$。然后我们枚举 $[l+1,r]$ 这个区间中每一个和 $l$ 颜色相同的球 $i$，考虑取出 $i$ 和 $l$ 相消。

第一种：只从右边取出 $[i+1,r]$ 的所有球，可以直接模拟求出 $x$ 表示剩余的球数，$y$ 表示这个过程中的杯子所需的最小大小，那么 $f_{l,r}=x+f_{l+1,i-1},g_{l,r}=\max(y,x+2,x+g_{l+1,i-1})$。

第二种：先取出 $l$，然后枚举一个 $j$，使得只从左边取 $[l+1,j]$，从右边取 $[i+1,j]$ 可以完全消除，假定在这个过程中需要的最小大小为 $x$，那么 $f_{l,r}=f_{j+1,i-1},g_{l,r}=\max(x+1,2,g_{j+1,i-1})$。

第三种：先取出 $l$，然后枚举一个 $j$，使得只从左边取 $[l+1,i-1]$，从右边取 $[j,r]$ 可以完全消除，假定在这个过程中需要的最小大小为 $x$，那么 $f_{l,r}=f_{i+1,j-1},,g_{l,r}=\max(x+1,2,g_{i+1,j-1})$。

发现在转移过程中都出现只从左边取 $[l_1,r_1]$，从右边取 $[l_2,r_2]$ 是否可以完全消除以及所需要的最小大小，所以考虑加一个辅助 DP $g_{l_1,r_1,l_2,r_2}$ 来表示，如果可以完全消除，那么为需要的最小大小，否则为 $\inf$，需要特判掉 $l_1>r_1$ 和 $l_2>r_2$ 的情况。

转移也是分别考虑取出 $l_1$ 这个球和 $r_2$ 这个球即可，这里以取出 $l_1$ 为例。

第一种：在 $[l_1+1,r_1]$ 这个区间中枚举一个和 $l_1$ 颜色相同的 $i$，那么就需要选择一个 $j$，使得 $g_{l_1,i-1,j,r_2}\ne \inf$ 且 $g_{i+1,r_1,l_2,j-1}\ne \inf$，那么 $g_{l_1,r_1,l_2,r_2}=\max(2,g_{l_1+1,i-1,j,r_2},g_{i+1,r_1,l_2,j-1})$。

第二种：在 $[l_2,r_2]$ 这个区间中枚举一个和 $l_1$ 颜色相同的 $i$，那么有两种选择，从右边直接拿，也就是从右边直接取 $[i+1,r_2]$，可以完全消除需要满足 $g_{1,0,i+1,r_2}\ne \inf$，且 $g_{l_1+1,r_1,l_2,i-1}\ne \inf$，那么 $g_{l_1,r_1,l_2,r_2}=\max(2,g_{1,0,i+1,r_2},g_{l_1+1,r_1,l_2,i-1})$。

或者选择一个 $j$，使得 $g_{l_1+1,j,i+1,r_2}\ne \inf$ 且 $g_{j+1,r_1,l_2,i-1}\ne \inf$，那么 $g_{l_1,r_1,l_2,r_2}=\max(2,g_{l_1+1,i-1,j,r_2}+1,g_{i+1,r_1,l_2,j-1})$。

最后就可以转移了，时间复杂度看起来是 $O(n^6)$ 的，但是可以过。

## 3. Code

```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
const int N=55,inf=0x3f3f3f3f;
int n;
unsigned int pre[N],val[N];
pii f[N][N];
int col[N],g[N][N][N][N],st[N];
bool visf[N][N],visg[N][N][N][N];
mt19937 ran(Name);
int check(int l1,int r1,int l2,int r2){
	int &res=g[l1][r1][l2][r2];
	if(visg[l1][r1][l2][r2])return res;
	visg[l1][r1][l2][r2]=1;
	if(l1>r1&&l2>r2)return res=0;
	if(l1>r1){
		int top=0;
		for(int i=r2;i>=l2;i--){
			st[++top]=col[i];
			tomax(res,top);
			if(top>1&&st[top]==st[top-1])
				top-=2;
		}
		if(top)return res=inf;
		return res;
	}
	if(l2>r2){
		int top=0;
		for(int i=l1;i<=r1;i++){
			st[++top]=col[i];
			tomax(res,top);
			if(top>1&&st[top]==st[top-1])
				top-=2;
		}
		if(top)return res=inf;
		return res;
	}
	res=inf;
	if((r2-l2+r1-l1)&1)return res;
	if(pre[r1]^pre[r2]^pre[l1-1]^pre[l2-1])return res;
	for(int i=l1+1;i<=r1;i++){
		if(col[i]!=col[l1])continue;
		for(int j=r2+1;j>=l2;j--)
			tomin(res,max({2,check(l1+1,i-1,j,r2)+1,check(i+1,r1,l2,j-1)}));
	}
	for(int i=r2;i>=l2;i--){
		if(col[i]!=col[l1])continue;
		tomin(res,max({2,check(1,0,i+1,r2),check(l1+1,r1,l2,i-1)})); 
		for(int j=l1+1;j<=r1;j++)
			tomin(res,max({2,check(l1+1,j,i+1,r2)+1,check(j+1,r1,l2,i-1)}));
	}
	for(int i=r2-1;i>=l2;i--){
		if(col[i]!=col[r2])continue;
		for(int j=l1-1;j<=r1;j++)
			tomin(res,max({2,check(l1,j,i+1,r2-1)+1,check(j+1,r1,l2,i-1)}));
	}	
	for(int i=l1;i<=r1;i++){
		if(col[i]!=col[r2])continue;
		tomin(res,max({2,check(l1,i-1,1,0),check(i+1,r1,l2,r2-1)}));
		for(int j=r2-1;j>=l2;j--)
			tomin(res,max({2,check(l1,i-1,j,r2-1)+1,check(i+1,r1,l2,j-1)}));		
		
	}
	return res;
}
pii dfs(int l,int r){
	if(l>r)return {0,0};
	if(visf[l][r])return f[l][r];
	visf[l][r]=1;
	pii &res=f[l][r];
	res={inf,inf}; 
	pii tmp=dfs(l+1,r);
	res=min(res,{tmp.first+1,tmp.second+1});
	for(int i=l+1;i<=r;i++){
		if(col[i]!=col[l])continue;
		int top=0,mx=0;
		for(int j=r;j>i;j--){
			st[++top]=col[j];
			tomax(mx,top);
			if(top>1&&st[top]==st[top-1])
				top-=2;
		}
		pii tmp1={top,mx},tmp2=dfs(l+1,i-1);
		pii tmp={tmp1.first+tmp2.first,max({tmp1.second,tmp1.first+2,tmp1.first+tmp2.second})};
		res=min(res,tmp);
		for(int j=r+1,mx;j>i;j--){
			mx=check(l+1,i-1,j,r);
			if(mx==inf)continue;
			pii tmp=dfs(i+1,j-1);
			res=min(res,{tmp.first,max({mx+1,2,tmp.second})});
		}
		for(int j=l+1,mx;j<i;j++){
			mx=check(l+1,j,i+1,r);
			if(mx==inf)continue;
			pii tmp=dfs(j+1,i-1);
			res=min(res,{tmp.first,max({mx+1,2,tmp.second})});
		} 
	}
	tmp=dfs(l,r-1);
	res=min(res,{tmp.first+1,tmp.second+1});
	for(int i=r-1;i>=l;i--){
		if(col[i]!=col[r])continue;
		int top=0,mx=0;
		for(int j=l;j<i;j++){
			st[++top]=col[j];
			tomax(mx,top);
			if(top>1&&st[top]==st[top-1])
				top-=2;
		}
		pii tmp1={top,mx},tmp2=dfs(i+1,r-1);
		pii tmp={tmp1.first+tmp2.first,max({tmp1.second,tmp1.first+2,tmp1.first+tmp2.second})};
		res=min(res,tmp);
		for(int j=l-1,mx;j<i;j++){
			mx=check(l,j,i+1,r-1);
			if(mx==inf)continue;
			pii tmp=dfs(j+1,i-1);
			res=min(res,{tmp.first,max({mx+1,2,tmp.second})});
		}
		for(int j=r-1,mx;j>i;j--){
			mx=check(l,i-1,j,r-1);
			if(mx==inf)continue;
			pii tmp=dfs(i+1,j-1);
			res=min(res,{tmp.first,max({mx+1,2,tmp.second})}); 
		}
	}
	return res;
}
signed main(){
	read(n);
	for(int i=1;i<=n;i++){
		read(col[i]);
		val[i]=ran();
	}
	for(int i=1;i<=n;i++)pre[i]=pre[i-1]^val[col[i]];
	dfs(1,n);
	write(f[1][n].first),Spa,write(f[1][n].second);
}
```
