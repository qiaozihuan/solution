非常好**凉心**出题人，使我重构四次代码。
## 解题思路
不难观察到，每次移动跳棋的操作等价于将该跳棋相对于其左侧的固定跳棋做一个对称。

我们考虑维护两个固定棋子区间 $(x_{i-1},x_{i})$ 内，有跳棋从这里出发的答案，并根据对称性反过来进行更新。

将答案表示为若干个极长连续段，每个段的答案相同。

从区间 $(x_{i-1},x_{i})$ 转移到 $(x_i,x_{i+1})$ 有三种情况（示意图中，颜色相同的一段代表一段答案相同的极长连续段）：

- $(x_{i-1},x_{i})$ 和 $(x_{i},x_{i+1})$ 长度相同：全部都能对称过去，整体 $+1$。
$$\color{black}{\blacksquare}\color{red}{\blacksquare\blacksquare}\color{blue}{\blacksquare\blacksquare\blacksquare}\color{black}{\blacksquare}\color{blue}{\blacksquare\blacksquare\blacksquare}\color{red}{\blacksquare\blacksquare}\color{black}{\blacksquare}$$  
- $(x_{i-1},x_{i})$ 的长度小于 $(x_i,x_{i+1})$：有新的一段连续段加入，答案为 $0$。
$$\color{black}{\blacksquare}\color{red}{\blacksquare\blacksquare}\color{blue}{\blacksquare\blacksquare\blacksquare}\color{black}{\blacksquare}\color{blue}{\blacksquare\blacksquare\blacksquare}\color{red}{\blacksquare\blacksquare}\color{green}{\blacksquare\blacksquare}\color{black}{\blacksquare}$$
:::align{center}
绿色表示新加入的部分，它们显然无法继续向左跳。
:::
- $(x_{i-1},x_{i})$ 的长度大于 $(x_i,x_{i+1})$：有一些转移不过去的连续段，要删除。
$$\color{black}{\blacksquare}\color{red}{\blacksquare\blacksquare}\color{blue}{\blacksquare\blacksquare\blacksquare}\color{black}{\blacksquare}\color{blue}{\blacksquare\blacksquare}\color{black}{\blacksquare\Box\Box}$$  
$$\color{black}{\blacksquare}\color{red}{\blacksquare\blacksquare}\color{blue}{\blacksquare\blacksquare\blacksquare}\color{black}{\blacksquare}\color{blue}{\blacksquare\blacksquare}\color{orange}{\blacksquare}\color{yellow}{\blacksquare\blacksquare}$$
:::align{center}
红色区间对称过去是不合法的移动（黄色段）。

蓝色区间有一部分对称过去不合法，故该部分删除（橙色段）。
:::
不难发现，连续段数量最大只有 $O(n)$，一共只会有 $O(n)$ 次加入操作。

尽量结合题面定义理解吧。

接下来考虑用什么东西去模拟这个过程。

不妨记所有编号为奇数的棋子为**对称中心**。

记录若干个形如 $(l,r,v)$ 的三元组，表示一段答案为 $v$，两端到对称中心距离分别为 $l,r$ 的连续段，按顺序丢进双端队列里。

因为可能有 $O(n)$ 个连续段，所以将 $v$ 的定义改为答案为 $i+v$，其中 $i$ 为最大对称次数。每次新加入一段，就令 $v\gets -i$。

如果在对称中心相同时对称，那么从队尾处删除或加入。

如果对称中心发生了变化，那么可以看做给当前连续段打上一些偏移量，在队头处理。

显然这个偏移量可以看做整体的一个永久懒标记。

可以对着上面的示意图手玩一下，加深理解。

这个双端队列每次的状态不能一一存储，要把询问离线，在现场二分到对应的连续段求答案。

再处理一下边界问题就做完了。

时间复杂度 $O(n+q\log{n})$。
## 参考代码
```cpp
#include<algorithm>
#include<iostream>
using namespace std;
typedef long long ll;
const ll INF=0x3f3f3f3f3f3f3f3f;
const int N=3e6+10,M=3e5+10;
ll xp[N];
struct ccf{
	ll pos;
	int id,ans;
}ask[M];
bool cmp1(ccf pre,ccf nxt){
	return pre.pos<nxt.pos;
}
bool cmp2(ccf pre,ccf nxt){
	return pre.id<nxt.id;
}
struct xld{
	ll l,r;
	int val;
}que[4*N];
int hd,tl;
ll laz;
int n,q;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>xp[i];
	}
	if(!(n&1)){
		xp[n+1]=INF-2;
		n++;
	}
	xp[0]=-INF,xp[n+1]=INF;
	tl=hd=2*N;
	for(int i=1;i<=q;i++){
		cin>>ask[i].pos;
		ask[i].id=i;	
		if(ask[i].pos>INF-2) return 1;
	}
	sort(ask+1,ask+q+1,cmp1);
	int j=1;
	que[hd]={1,INF,0};
	for(int i=1;i<=n;i+=2){
		if(i>1){
			ll tmp=xp[i]-2*xp[i-1]+xp[i-2];
			laz+=tmp;
			if(tmp>0){
				hd--;
				que[hd]={1-laz,que[hd+1].l-1,1-i};
			}else if(tmp<0){
				while(que[hd].r+laz<1) hd++;
				que[hd].l=1-laz; 
			}
		}
		while(ask[j].pos==xp[i-1]) j++;
		while(j<=q&&ask[j].pos<xp[i]){
			int L=hd,R=tl;
			while(L<=R){
				int mid=(L+R)/2;
				if(xp[i]-ask[j].pos>=que[mid].l+laz){
					ask[j].ans=que[mid].val+i-1;
					L=mid+1;
				}else R=mid-1;
			}
			j++;
		}
		if(xp[i+1]-xp[i]>xp[i]-xp[i-1]){
			tl++;
			que[tl]={que[tl-1].r+1,xp[i+1]-xp[i]-1-laz,-i};
		}else if(xp[i+1]-xp[i]<xp[i]-xp[i-1]){
			while(que[tl].l+laz>xp[i+1]-xp[i]-1) tl--;
			que[tl].r=xp[i+1]-xp[i]-1-laz;
		}
		while(ask[j].pos==xp[i]) j++;
		while(j<=q&&ask[j].pos<xp[i+1]){
			int L=hd,R=tl;
			while(L<=R){
				int mid=(L+R)/2;
				if(ask[j].pos-xp[i]>=que[mid].l+laz){
					ask[j].ans=que[mid].val+i;
					L=mid+1;
				}else R=mid-1;
			}
			j++;
		}
	}
	sort(ask+1,ask+q+1,cmp2);
	for(int i=1;i<=q;i++){
		cout<<ask[i].ans<<'\n';
	}
	return 0;
}
```
[AC record](https://www.luogu.com.cn/record/232371658)

Written by [toolong114514](/user/477821) on 2025/8/21.
