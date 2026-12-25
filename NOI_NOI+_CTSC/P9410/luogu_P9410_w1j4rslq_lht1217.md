## [传送门](https://www.luogu.com.cn/problem/P9410)

前置知识：**并查集**，**分块**。

这道题是区间修改，集合查询。

区间修改对应**分块**。集合查询用**并查集**。

- 我们用 $size_{i,j}$ 表示以 $i$ 为父亲的集合中属于第 $j$ 块的个数。设块数为 $cnt$，块长为 $len$。

- 所以进行分块时，块长要合理，否则不是空间炸了，就是时间炸了。我的做法： $len=\sqrt{n}\times3$。卡过去了。

- 能覆盖整块的用 $tag_i$ 去维护。零散的的直接放入 $val$ 数组中即可。

- 用 $val_i$ 表示以 $i$ 为父亲的集合中的人数。（处理散块流出的人数）。

- 输出的答案 $ans=val_{fa_x}+\sum_{i=1}^{cnt}size_{fa_x,i}\times tag_i$。

最终空间复杂度为 $O(n\sqrt{n})$，时间复杂度为 $O(m\sqrt{n})$。

附上参考代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200002
#define M 152
#define re register
#define il inline
#define ll long long
il int read(){
    int x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-') f=-1; ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-48; ch=getchar();}
    return x*f;
}
il void write(ll x){
	if(x<0) putchar('-'),x=-x;
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
int n,m,cnt,len;
int bel[N];
int st[M],ed[M];
ll tag[M];
int fa[N],sz[N][M];
ll val[N];
il int find(int x){
	return x==fa[x]?x:fa[x]=find(fa[x]);
}
il void merge(int x,int y){
	int fx=find(x),fy=find(y);
	if(fx==fy) return;
	fa[fx]=fy;
	val[fy]+=val[fx];
	for(int i=1;i<=cnt;i++) sz[fy][i]+=sz[fx][i];
}
il void update(int x,int y,int w){
	int bx=bel[x],by=bel[y];
	if(bx==by){
		for(re int i=x;i<=y;i++) val[find(i)]+=w;
	}
	else{
		for(re int i=x;i<=ed[bx];i++) val[find(i)]+=w;
		for(re int i=bx+1;i<=by-1;i++) tag[i]+=w;
		for(re int i=st[by];i<=y;i++) val[find(i)]+=w;
	}
}
il ll query(int x){
	int f=find(x);
	ll res=val[f];
	for(int i=1;i<=cnt;i++) res+=tag[i]*sz[f][i];
	return res;
}
int main(){
	n=read(); m=read();
	len=sqrt(n)*3;
	for(re int i=1;i<=n;i+=len){
		cnt++;
		st[cnt]=i;
		ed[cnt]=min(i+len-1,n);
		for(re int j=st[cnt];j<=ed[cnt];j++){
			fa[j]=j;
			sz[j][cnt]=1;
			bel[j]=cnt;
		}
	}
	int op,x,y,w;
	while(m--){
		op=read();
		switch(op){
			case 1:
				x=read(); y=read();
				merge(x,y);
				break;
			case 2:
				x=read(); y=read(); w=read();
				update(x,y,w);
				break;
			case 3:
				x=read();
				write(query(x));putchar('\n');
				break;
		}
	}
	return 0;
}
```
