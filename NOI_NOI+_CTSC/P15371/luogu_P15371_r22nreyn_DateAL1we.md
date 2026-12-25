鲜花：众所周知，胡桃日文写作くるみ，也就是 Kurumi。

### 正文：

首先约定与点 $1$ 有连边的点为特殊点。

这里给出几个简单的结论。

- 当存在相邻特殊点距离大于 $2$ 时，Kurumi 一定无法追上七罪。

- 所有相邻特殊点距离均为 $1$，则一步杀。

- 所有相邻特殊点距离均为 $2$，则追不上。

那么现在剩下的情况的距离**一定存在且仅存在 $1$ 和 $2$** 。我们考察什么时候七罪会被逮捕。

如果七罪的左右都是特殊点，Kurumi 在点 $1$，那么此时就被一步杀了。接下来是一些手玩，可以玩出所有的斩杀线。

这里直接给张图（都是七罪走完第一步，该 Kurumi 走，注意是顺时针看）：

![](https://cdn.luogu.com.cn/upload/image_hosting/m3u0r936.png)

如果七罪在 $2,2,2$ 中间，那么显然 Kurumi 往随意一个 $1$ 那边错步数，走回来之后七罪就会触发斩杀线。

如果七罪在 $1,1,2,1$ 中间，Kurumi 往单独的 $1$ 那边错步数（上图中的点 $7$），七罪被赶着往另一边走（上图中的点 $4$），两步后一样触发斩杀线。

在 $2,2,1$ 中间是类似的，都是占住单独的 $1$ （上图中的点 $7$）往另一边赶，然后两步斩杀。

如果不是上述任何一种情况，Kurumi 也可以通过类似的走 $1$ 错步数，一直把七罪往一边赶。但是如果只有 $2,1,2,1$ 的循环，则永远赶不到头。

发现所有的斩杀点都是同样的击杀步数，所以我们标记所有斩杀点，找到一个离最近斩杀点的距离最远的非特殊点算步数即可。

但是这样不是很好写，考虑更简单的做法。两个斩杀点一定是 $2$ ，且中间不会有连续的 $1$ 或 $2$。所以步数正好为最长的 $2,1,2,1 \cdots 2$ 长度减一，除以 $4$ 下取整再乘 $3$（自己走一下就知道咋来的了）。

这里贴下代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+15;
int T,n,m,a[N],cnt,b[N];
void work(){
	memset(a,0,sizeof(a));
	cnt=0;
	cin>>n>>m;
	for(int i=1;i<=m;i++) cin>>a[i];
	for(int i=2;i<=m;i++) b[++cnt]=a[i]-a[i-1];
	b[++cnt]=(n-a[m])+(a[1]-1);
	int A=(b[1]!=b[cnt]),B=1,C=1;
	for(int i=1;i<=cnt;i++){
		if(b[i]==b[i-1]) A=0;
		if(b[i]!=1) B=0;
		if(b[i]!=2) C=0;
		if(b[i]>2) return cout<<"taixunle\n",void();
	}
	if(A) return cout<<"taixunle\n",void();
	if(B) return cout<<"2\n",void();
	if(C) return cout<<"taixunle\n",void();
	int maxn=0,len=0;
	for(int i=1,L=cnt;i<=L;i++) b[++cnt]=b[i];
	for(int i=1;i<=cnt;i++){
		if(b[i]!=b[i-1]) ++len;
		else maxn=max(maxn,len-(b[i]==1)),len=(b[i]==2);
	}
	cout<<((maxn-1)/4*3+4)*2<<'\n';
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>T;
	while(T--) work();
	return 0;
}
```

好了题解结束，谢谢观看。
