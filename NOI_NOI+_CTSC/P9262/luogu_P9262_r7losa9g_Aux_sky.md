很有意思的一道题。

显然很多操作都是无效的，我们可以将无效操作删除，具体地：

1. 两个相同操作 X .... X，以 L 举例，若中间不存在向右的 P 操作，后面的 L 不会对矩阵造成影响，不妨将其删掉。
2. 两个相反方向操作，即一左一右/一上一下，如果它们相邻，显然只有后一个会对矩阵造成影响，不妨将前一个删掉。

以上操作都不难用栈维护。

经过这两种删除操作后，操作序列满足以下性质：

1. 任意两个相同操作之间相隔一个相反方向的操作。
2. 任意两个同类型（上下或左右）操作不相邻。
   
我们惊奇地发现满足以下性质的操作序列一定是形如 GLDP，GLDP，GLDP..... 的“转圈”操作，且每次转的方向是一致的。

我们不妨先暴力做完前 $O(1)$ 个操作使得所有方块集中在一个角落并满足序列长度是 $4$ 的倍数。

手摸一下可以发现，转完一圈后整个拼图的形状是不变的，因此我们可以确定，每个有方块的位置 $(x,y)$，都可以唯一对应一个转圈后的位置 $P(x,y)$，于是跳 $k$ 步的过程就可以用倍增来优化了。

拉出置换环可以做到 $O(nm)$，但是 $n,m\le500$，我认为倍增会方便一点。

时间复杂度 $O(k+nm\log{k})$

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned ll
const int N=505,M=5e5+5;
int num[N],iv[N],n,m,k,st[M],pre[N*N],go[N*N][25],t[N*N],res[N*N],cnt[N];
char s[N*N],ans[N*N];
int id(int x,int y){return (x-1)*m+y;}
void change(int type){
	for(int i=1;i<=max(n,m);++i)
		cnt[i]=(type%2==0?0:type==1?n+1:m+1);
	for(int i=1;i<=n*m;++i)
		res[i]=0;
	if(!type){
		for(int i=1;i<=n;++i)
			for(int j=1;j<=m;++j)
				if(pre[id(i,j)])res[id(++cnt[j],j)]=pre[id(i,j)];
	}
	if(type==1){
		for(int i=n;i;--i)
			for(int j=1;j<=m;++j)
				if(pre[id(i,j)])res[id(--cnt[j],j)]=pre[id(i,j)];
	}
	if(type==2){
		for(int j=1;j<=m;++j)
			for(int i=1;i<=n;++i)
				if(pre[id(i,j)])res[id(i,++cnt[i])]=pre[id(i,j)]; 
	}
	if(type==3){
		for(int j=m;j;--j)
			for(int i=1;i<=n;++i)
				if(pre[id(i,j)])res[id(i,--cnt[i])]=pre[id(i,j)];
	}
	memcpy(pre,res,sizeof(pre));
}
int main(){
	num['D']=1;
	num['L']=2;
	num['P']=3;
	iv[0]=1;
	iv[2]=3;
	iv[3]=2;
	cin>>n>>m;
	for(int i=1;i<=n;++i)
		for(int j=1;j<=m;++j){
			cin>>s[id(i,j)];
			if(s[id(i,j)]!='.')pre[id(i,j)]=id(i,j);
		}
	s[0]='.';
	cin>>k;
	for(int i=1;i<=k;++i){
		char ch;
		cin>>ch;
		int t=num[(int)ch];
		st[++st[0]]=t;
		while(st[0]>1&&(st[st[0]]==iv[st[st[0]-1]]||st[st[0]]==st[st[0]-1]))st[st[0]-1]=t,--st[0];
		if(st[0]>2&&st[st[0]-2]==st[st[0]])--st[0];
	}
	if(st[0]<=12){
		for(int i=1;i<=st[0];++i)
			change(st[i]);
		for(int i=1;i<=n;++i){
			for(int j=1;j<=m;++j)
				cout<<s[pre[id(i,j)]];
			cout<<endl;
		}
		return 0;
	}
//	printf("%d\n",st[0]);
	for(int i=1;i<=(st[0]+3)%4+5;++i)
		change(st[i]);
	for(int i=1;i<=n*m;++i)
		if(pre[i])t[pre[i]]=i;
	for(int i=(st[0]+3)%4+6;i<=(st[0]+3)%4+9;++i)
		change(st[i]);
	for(int i=1;i<=n*m;++i)
		if(pre[i])go[t[pre[i]]][0]=i;
	for(int i=1;i<=n*m;++i)
		ans[i]='.';
	for(int j=1;j<=20;++j)
		for(int i=1;i<=n*m;++i)
			go[i][j]=go[go[i][j-1]][j-1];
	int np=(st[0]-((st[0]+3)%4+5))/4;
	for(int i=1;i<=n*m;++i){
		if(s[i]=='.')continue;
		int x=t[i];
		for(int j=20;j>=0;--j)
			if((np>>j)&1)x=go[x][j];
		ans[x]=s[i];
	}
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j)
			cout<<ans[id(i,j)];
		cout<<endl;
	}
	return 0;
}
```

:::
