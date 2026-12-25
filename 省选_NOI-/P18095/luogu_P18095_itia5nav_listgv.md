题意：找一棵 $n$ 个节点的树，然后选一个起点，在树上随意跳点，每个点仅到达一次，且跳的距离为 $1,2,3$ 的次数分别为 $a_1,a_2,a_3$ ，其中 $a_1+a_2+a_3=n-1$。

首先我们考虑说，如果 $a_1,a_2,a_3$ 特别大，而且我们已经构建好了 $a_1,a_2,a_3$ 比较小时候的树，有没有把多余的这些消耗掉的办法。

$a_1$ 巨大，那直接拉一条链出去。

$a_2$ 巨大，那考虑一个菊花状物，我们可以在非花心节点上反复横跳。

$a_3$ 巨大，也是考虑菊花状物，反复横跳。

注意到只要树中存在一条长度为 $3$ 的链且当前跳到的点不在这个链的中心，我们就可以构造这样一个菊花来满足要求，那我们把 $a_1,a_2,a_3$ 比较小的时候的树建出来再扩展即可。

然后就是丧心病狂的八大神秘注意力分讨。（为了方便，下图跳的起点都是 $1$。）

+ $a_1=n-1$：显然连一条链就可以了。

+ $a_2=n-1$：无解。

+ $a_1\ge1,a_2\ge1$：简单建出菊花。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/0qxy62dj.webp)

+ $a_1\ge1,a_3\ge4$：绕来绕去建出菊花。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/htj380dq.webp)

+ $a_1\ge2,a_3\ge1$：简单建出链

  ![](https://cdn.luogu.com.cn/upload/image_hosting/ymllmtqh.webp)

+ $a_2\ge2,a_3\ge1$：自己看吧不说了。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/y6s82jvp.webp)

+ $a_3\ge7$：请输入文本。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/7999j1hb.webp)

+ $a_2\ge1,a_3\ge5$：好啊，就是你害的我苦苦调了半个小时最后发现漏了。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/0nujilt0.webp)


通过程序枚举，可以发现上面八种情况确实覆盖了所有输入可能。我们应该感谢出题人保证了 $n\ge8$。

然后减去初始建树所消耗的跳的距离计数，再一步一步扩张即可。具体见代码。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int t,n,a,b,c,tot;
vector<int>e1,e2;
void ade(int x,int y){
	e1.push_back(x);
	e2.push_back(y);
}
int core[10],now;
void init(int c0,int c1,int c2,int c3,int c4,int x){
	core[1]=c0,core[2]=c1,core[3]=c2,core[4]=c3,core[5]=c4,now=x;
	tot=max({c0,c1,c2,c3,c4});
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>t;
	while(t--){
		cin>>n>>a>>b>>c;
		e1.clear(),e2.clear(),tot=0;
		if(a==n-1)init(0,0,1,0,0,3);
		else if(a>=1&&b>=1)ade(2,1),ade(1,3),init(0,2,1,3,0,4),a-=1,b-=1;
		else if(a>=1&&c>=4)ade(3,6),ade(6,1),ade(1,2),ade(2,5),ade(1,4),init(3,6,1,2,5,2),a-=1,c-=4;
		else if(a>=2&&c>=1)ade(3,2),ade(2,1),ade(1,4),init(3,2,1,4,0,4),a-=2,c-=1;
		else if(b>=2&&c>=1)ade(3,1),ade(1,4),ade(4,2),init(0,3,1,4,2,4),b-=2,c-=1;
		else if(c>=7)ade(7,4),ade(4,1),ade(1,8),ade(8,5),ade(5,2),ade(1,6),ade(8,3),init(7,4,1,8,5,4),c-=7;
		else if(b>=1&&c>=5)ade(1,3),ade(1,5),ade(1,7),ade(2,5),ade(3,6),ade(4,7),init(0,3,1,7,4,4),b-=1,c-=5;
		else{
			cout<<"-1\n";
			continue;
		}
		while(c--){
			if(now==3);
			else if(now==1)ade(core[3],core[now=4]=++tot);
			else if(now==2)ade(core[4],core[now=5]=++tot);
			else if(now==4)ade(core[2],core[now=1]=++tot);
			else if(now==5)ade(core[3],core[now=2]=++tot);
		}
		if(now==5)swap(core[1],core[5]),swap(core[2],core[4]),now=1;
		while(b--){
			if(now==5);
			else if(now==1)ade(core[2],core[now=3]=++tot);
			else if(now==2)ade(core[3],core[now=4]=++tot);
			else if(now==3)ade(core[2],core[now=1]=++tot);
			else if(now==4)ade(core[3],core[now=2]=++tot);
		}
		while(a--){
			ade(core[now],++tot);
			core[now]=tot;
		}
		for(int i=0;i<e1.size();++i)cout<<e1[i]<<" "<<e2[i]<<"\n";
		for(int i=1;i<=n;++i)cout<<i<<" \n"[i==n];
	}
	return 0;
}
```
:::
