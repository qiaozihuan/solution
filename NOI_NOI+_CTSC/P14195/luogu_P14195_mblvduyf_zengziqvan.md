首先要通过询问距离在原环上尽量远的两个点使得这两个点的最短路 $<n/2$，这个可以通过下述做法 $O(1)$ 次查询做到。

- 令 $u=n,v=(n+1)/2$。

- 不断执行以下操作：

  - 查询 $u,v$ 距离，若 $<n/2$ 直接退出。

  - 如果 $n$ 是偶数，令 $u\gets u+1,v\gets v+1$。

  - 否则一开始令 $u\gets u+1$，之后交替增加，这样可以保证不重不漏。

因为只有可能在 $u,v$ 其中之一与弦的两端点距离分别为 $x,y$ 且 $|y-x|\le 1$ 时，才能使得最短路径不一定经过弦。而经过旋转 $2\sim 3$ 次就可以破坏该条件。

我们找到距离 $u$ 最近的弦的端点在 $u$ 的哪一侧，这个直接查询 $u+1,v$ 与 $u-1,v$ 即可。

特别地如果两个条件都不满足说明 $u$ 就是弦一端，啥都不干就行。

下面开始二分，这里以端点在 $u+1$ 一侧为例。

上界为 $0$，下界为 $n/2$。

![](https://cdn.luogu.com.cn/upload/image_hosting/6ybsd8cl.png)

如果 $dis(u+mid,v)=dis(u,v)-mid$，也即最短距离**恰好**能够缩 $mid$，说明 $x$ 在 $u+mid$ 右边，故 $l=mid+1$。

由于 $u,v$ 的最短路径必定是 $u\to x\to y\to v$，故这是充要条件。

最终的 $mid$ 表示弦的其中一个端点是 $u+mid$。

另一个端点也是好求的，必定有 $v$ 与 $y$ 的距离是 $dis(x,v)-1$，直接判断即可。

使用 $\log n+O(1)$ 次询问。

当然为了防止询问重复，可以用 map 存储询问过的点对。

```c++
void solve() { mp.clear();
	cin>>n;
	int st=n,ed=(n+1)/2,nw=1;
	while(1) {
		if(Ask(st,ed)<n/2) break;
		if(n&1) nw?(st=nxt(st),nw^=1):(ed=nxt(ed),nw^=1);
		else st=nxt(st),ed=nxt(ed);
	}
	int d=Ask(st,ed),pos=0,d1=Ask(pre(st),ed),d2=Ask(nxt(st),ed);
	if(d1==d-1) {
		int l=0,r=n/2;
		while(l<=r) {
			int mid=l+r>>1;
			if(Ask(pr(st,mid),ed)==d-mid) {
				pos=mid,l=mid+1;
			} else r=mid-1;
		}
		st=pr(st,pos);
	} else if(d2==d-1) {
		int l=0,r=n/2;
		while(l<=r) {
			int mid=l+r>>1;
			if(Ask(nt(st,mid),ed)==d-mid) {
				pos=mid,l=mid+1;
			} else r=mid-1;
		}
		st=nt(st,pos);
	} 
	d=Ask(st,ed)-1;
	int ps1=pr(ed,d),ps2=nt(ed,d);
	if(Ask(ps1,st)==1) Puts(st,ps1);
	else if(Ask(ps2,st)==1) Puts(st,ps2);
	else Puts(st,ed);
	return ;
}
```
