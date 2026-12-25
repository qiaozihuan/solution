# Solution

SA 好题。

先按照板子求出 $sa$ 数组 和 $height$ 数组。

$height$ 数组有一个显而易见的性质，即第 $i$ 名后缀与第 $j$ 名后缀的 LCP 为：
$$
\min_{t=i+1}^{j}{height[t]}
$$
其中 $i<j$。

本题求每个串的最长公共子串，可以把所有串放在一起跑 SA。我们先用一个数组 $d$ 表示第 $i$ 个后缀所属串。那么任意两个串的最长公共子串显然为**两个串的所有后缀的 LCP 的最大值。**

因为卡空间，所以不能用 st 表，开一个数组维护枚举时所属串的最值即可。

时间复杂度 $O(m \log_{2} m+nm)$，$n$ 为字符串的数量，$m$ 表示所有字符串的长度。

# Code


```cpp
#include <iostream>
#include <string.h>
const int N=2e6+5;
char s[N];
int x[N],y[N],c[N],sa[N],d[N],rk[N],height[N],n,m;
int w[55],ans[55][55];
void get_sa(){
	for(int i=1;i<=n;++i) c[x[i]=s[i]]++;
	for(int i=1;i<=m;++i) c[i]+=c[i-1];
	for(int i=n;i;i--) sa[c[x[i]]--]=i;
	for(int t=1;t<=n;t<<=1){
		memset(c,0,sizeof c);
		for(int i=1;i<=n;++i) y[i]=sa[i];
		for(int i=1;i<=n;++i) c[x[y[i]+t]]++;
		for(int i=1;i<=m;++i) c[i]+=c[i-1];
		for(int i=n;i;i--) sa[c[x[y[i]+t]]--]=y[i];
		memset(c,0,sizeof c);
		for(int i=1;i<=n;++i) y[i]=sa[i];
		for(int i=1;i<=n;++i) c[x[y[i]]]++;
		for(int i=1;i<=m;++i) c[i]+=c[i-1];
		for(int i=n;i;i--) sa[c[x[y[i]]]--]=y[i];
		m=0;
		for(int i=1;i<=n;++i) y[i]=x[i];
		for(int i=1;i<=n;++i){
			if(y[sa[i]]==y[sa[i-1]] && y[sa[i]+t]==y[sa[i-1]+t])
				x[sa[i]]=m;
			else x[sa[i]]=++m;
		}
		if(m==n) return ;
	}
}
void get_rk(){
	for(int i=1;i<=n;++i) rk[sa[i]]=i;
	for(int i=1,k=0;i<=n;++i){
		if(rk[i]==1) continue;
		if(k) k--;
		int j=sa[rk[i]-1];
		while(i+k<=n && j+k<=n && s[i+k]==s[j+k]) k++;
		height[rk[i]]=k;
	}
}
int main(){
	int p;scanf("%d",&p);
	n=0;
	for(int i=1;i<=p;++i){
		char t[N];
		scanf("%s",t+1);
		int k=strlen(t+1);
		for(int j=1;j<=k;++j) s[++n]=t[j],d[n]=i;
		s[++n]=(char)i;
	}
	m=150;
	get_sa();
	get_rk();
	memset(w,0x7f,sizeof w);
	for(int i=2;i<=n;++i){
		for(int j=1;j<=p;++j) w[j]=std::min(w[j],height[i]);
		w[d[sa[i-1]]]=height[i];
		int now=d[sa[i]];
		for(int j=1;j<=p;++j) ans[now][j]=ans[j][now]=std::max(ans[now][j],w[j]); 
	}
	for(int i=1;i<=p;++i,printf("\n"))
		for(int j=1;j<=p;++j) if(i!=j) printf("%d ",ans[i][j]);
}
```
