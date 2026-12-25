### 题意

求出 s 的每次修改后所有连续字串中 `bessie` 出现次数之和。

### 分析

先考虑不修改怎么做。考虑暴力枚举 `bessie` 的左端点 $l$，向后扫在 $r$ 匹配了一个完整的 `bessie`，则贡献位 $(n-r+1)\times l$。记录指针匹配当前到 `bessie` 的哪一位。

尝试将这个暴力放在线段树上做。则一个区间的贡献显然可以分为几部分：
+ 左儿子区间的贡献
+ 右儿子区间的贡献
+ 左端点在左区间，右端点在右区间的贡献

前两个是容易的，思考怎么计算第三个。

记 $g_{x,i}$ 表示在区间 $x$ 内有多少个左端点在区间指针能指到第 $i$ 位。为了方便更新 $g_{x,i}$，再记录 $a_{x,i}$ 表示在区间 $x$ 内，左端点指针为 $i$，经过这个区间的匹配，右端点指针为多少。

则不难得出 

$$g_{x,i}=g_{rson,i}+\sum_{a_{rson,j}=i}g_{lson,j}$$

但是只有 $g$ 和 $a$ 还不够。再记 $b_{x,i}$ 表示 $x$ 区间内一开始指针为 $i$ 的贡献。则有：

$$sum_{x}=sum_{lson}+sum_{rson}+\sum_{i=0}^5 g_{lson,i}\times b_{rson,i}$$

得到答案了，再考虑一下 $a$ 和 $b$ 的计算。也是显然的。

$$ a_{x,i}=a_{rson,a_{lson,i}}$$

$$ b_{x,i}=b_{lson,i}+b_{rson,a_{lson,i}}$$

初始化是简单的，与暴力类似。具体见代码。

### 代码

::::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
string st,nd={"bessie"};
int n,m;
int sum[800010],g[800010][6],a[800010][6],b[800010][6]; 
void pushup(int x){
	int ls=x<<1,rs=x<<1|1;
	sum[x]=sum[ls]+sum[rs];
	for(int i=0;i<=5;i++){
		a[x][i]=a[rs][a[ls][i]];
		b[x][i]=b[ls][i]+b[rs][a[ls][i]];
		g[x][i]=g[rs][i];
		for(int j=0;j<=5;j++)
			if(a[rs][j]==i)
				g[x][i]+=g[ls][j];
		sum[x]+=g[ls][i]*b[rs][i];
	}
}
void update(int x,int l,int r,int k,char ch){
	if(l==r){
		for(int i=0;i<5;i++){
			if(ch==nd[i])
				a[x][i]=i+1,b[x][i]=0;
			else a[x][i]=i,b[x][i]=0;
		}
		if(ch=='e')
			a[x][5]=0,b[x][5]=n-l+1;
		else a[x][5]=5,b[x][5]=0;
		for(int i=0;i<=5;i++)
			g[x][i]=0;
		g[x][a[x][0]]++;
		sum[x]=0; 
		return;
	}
	int mid=(l+r)>>1;
	if(k<=mid)update(x<<1,l,mid,k,ch);
	else update(x<<1|1,mid+1,r,k,ch);
	pushup(x);
}
signed main(){
	cin>>st;
	n=st.size();
	st=' '+st;
	for(int i=1;i<=n;i++)
		update(1,1,n,i,st[i]);
	printf("%lld\n",sum[1]);
	scanf("%lld",&m);
	while(m--){
		int x;
		char ch;
		scanf("%lld",&x);
		cin>>ch;
		update(1,1,n,x,ch);
		printf("%lld\n",sum[1]);
	}
	return 0; 
}
```
::::
