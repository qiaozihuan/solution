**注意，后面所说的高度大小或高低皆指 $p_i$ 大小。**

首先，遇到这类题目应该多看看特殊性质。
 - 考虑特殊性质 A 怎么做，由于全是正数所以显然递减排列最优。
 - 考虑特殊性质 B 怎么做，由于全是负数所以最先想到的自然是全部递增，但除非 $n = 1$，不然不连通。一个简单的做法是将 $p_1$ 改为 $n$，此时边权和即为 $\sum_{i=2}^n{a_i}$。但这并不一定最优。由于每对 $(i,j)$ 对应的边权是位置靠后的 $j$ 的权值 $a_j$，于是我们从后考虑，使得每个后缀在不考虑与前缀连通的情况下取最大值。若在此后缀前添加一个数，为保持连通，增加的边权值最优为后缀最大权值。要维护能够使每次都能取最优，只需让每个后缀最大值对应的高度在能满足它后缀最值的区间中最低即可，其他位置对应的排列值则递增，通过调整相邻的这种区间最大与最小高度就能满足连通。

下面是特殊性质 B 局部参考代码。

```cpp
int mx=-N*N;
for(int i=n;i>1;i--)ans+=(mx=max(mx,a[i])),vis[i]=(a[i]==mx);
int now=n+1,lst;
for(int i=n;i;i--)
  if(vis[i]){
	int j=i;
    while(j>1&&!vis[j-1])p[--j]=--now;
    p[i]=--now;
    if(i<n){
    	if(j==i)swap(p[i],p[lst]);
    	else swap(p[i-1],p[lst]);
    }
	lst=i;
  }
```

剩余情况就是上述两种的结合。当存在后缀权值为负数的情况就考虑利用特殊性质 B 的方法，其他负权点则直接单调递增，通过与正数点连边从而连通，再微调负权点高度使得后缀负权点能同其他点连通。

最后给出核心代码。

```cpp
inline void solve(){
	int n=read();//输入
	for(int i=1;i<=n;i++)a[i]=read();
	if(n==1){puts("0\n1");return;}
	if(n==2){print(a[2]),puts("\n2 1");return;}
	int ans=0;
	int r=n;
	while(a[r]<0)--r;//判断后缀负权点
	if(r<=1){//全负
		int mx=-N*N;
		for(int i=n;i>1;i--)ans+=(mx=max(mx,a[i])),vis[i]=(a[i]==mx);
		int now=n+1,lst;
		for(int i=n;i;i--)
		if(vis[i]){
			int j=i;
			while(j>1&&!vis[j-1])p[--j]=--now;
			p[i]=--now;
			if(i<n){
				if(j==i)swap(p[i],p[lst]);
				else swap(p[i-1],p[lst]);
			}
			lst=i;
		}
	}else if(r==n){//无后缀负
		int now=0;
		for(int i=n;i;i--)
		if(a[i]>=0)p[i]=++now,ans+=a[i]*(i-1LL);
		for(int i=1;i<=n;i++)
		if(a[i]<0)p[i]=++now;
	}else{//有后缀负
		int mx=-N*N;
		for(int i=n;i>r;i--){
			if(a[i]>=0)break;
			ans+=(mx=max(mx,a[i])),vis[i]=(a[i]==mx);
		}
		int now=n+1,lst;
		for(int i=n;i>r;i--)
		if(vis[i]){
			int j=i;
			while(j-1>r&&!vis[j-1]){
				--j;
				if(a[j]<0)p[j]=--now;
			}
			p[i]=--now;
			if(i<n){
				if(j==i)swap(p[i],p[lst]);
				else swap(p[i-1],p[lst]);
			}
			lst=i;
		}
		now=0;
		int gn=1;
		for(int i=r;i;i--)
		if(a[i]>=0)p[i]=++now,ans+=a[i]*(i-1LL);
		for(int i=1;i<r;i++)
		if(a[i]<0)p[i]=++now,gn=i;
		swap(p[gn],p[lst]);//调整连通
	}
	print(ans),puts("");//输出
	for(int i=1;i<=n;i++)
	print(p[i]),putchar(i==n?'\n':' ');
}
```
