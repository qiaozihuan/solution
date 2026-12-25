本篇题解使用了一种非确定性算法。

先考虑一些比较简单的分数，如 $X\le 5000$。

不难发现这个范围和我们能生成的树的点数大小一样，考虑依据这个特点设计策略：对于给定的 $X$：

- $X>1$：把树连成一颗以 $X$ 为中心的菊花。

- $X=1$：把树连成一条链。

即使被删掉一半左右的边，也可以通过判断每个点的度数是否 $\ge 2$ 来获取信息求解。

再看 $X\le 25000000$，不难发现 $25000000=5000^2$，第一个做法用一个菊花表示出了答案，那对于这档分能否表示出两个大小分别是 $x,y$ 的菊花，并用 $xy$ 表示出答案？

遗憾的是，这个做法很有问题，因为删边会让我们难以确定具体的 $x,y$，而且就算一条边不删也无法用 $5000$ 个点拼出两个大小乘积为 $2.5\times 10^7$ 的菊花。

不过这到给了启发，考虑使用一种更高效的表示方法：二进制位，考虑拆位来表示 $X$。

对于三个点 $a,b,c$，可以通过 $c$ 连接的是 $a$ 还是 $b$ 来表示这一位是 $0$ 还是 $1$，对于一个 $X\le 10^{18}$，只需要 $60$ 个三元结构就能表示其信息。

这样消耗的点数是极小的，可以拷贝 $20$ 份这个结构，只有对于其中某个三元结构，它的 $20$ 个副本都被删掉了关键边，这一位信息才会缺失，而这样的概率是极小的。

对于剩下的 $1400$ 个节点，可以连成一颗随机树，既能保持连通性，也能干扰决策减小删掉关键边的概率。

当然，这样可能还不够，grader 可能会依据神秘删边策略来删掉边，为了防止信息缺失，最好依据某个常数种子随机一个置换，并替换原来的编号，并在还原信息时解秘回来。这里我选的种子是 $844$（~~好恶臭的数字~~）。

```cpp
#include <bits/stdc++.h>
using namespace std;
long long setN(int n);

typedef long long ll;
int p[5005];
vector<pair<int,int>>Alice(){
	ll X=setN(5000);
	mt19937 rnd(time(0));
	vector<pair<int,int>>E;
	for(int i=0;i<=59;i++){
		int c=((X>>i)&1);
		for(int j=0;j<20;j++){
			int ida=i*60+j*3+1;
			int idb=i*60+j*3+2;
			int idc=i*60+j*3+3;
			E.push_back(make_pair(ida,idb));
			if(c==1)E.push_back(make_pair(idc,ida));
			if(c==0)E.push_back(make_pair(idc,idb));
			int leaf=rnd()%1399+3601;
			E.push_back(make_pair(idc,leaf));
		}
	}
	// 3601~5000
	for(int i=2;i<=1400;i++){
		int fat=rnd()%(i-1)+1;
		E.push_back(make_pair(fat+3600,i+3600));
	}
	for(int i=1;i<=5000;i++)p[i]=i;
	int sd=844;
	mt19937 rng(sd);
	shuffle(p+1,p+1+5000,rng);
	vector<pair<int,int>>_E;
	for(auto v:E){
		int x=p[v.first],y=p[v.second];
		_E.push_back(make_pair(x,y));
	}
	return _E;
}

int _p[5005],_pos[5005];
vector<int>G[5005];
long long Bob(vector<pair<int,int>>V){
	for(int i=1;i<=5000;i++)_p[i]=i;
	int _sd=844;
	mt19937 _rng(_sd);
	shuffle(_p+1,_p+1+5000,_rng);
	for(int i=1;i<=5000;i++)_pos[_p[i]]=i;
	for(auto v:V){
		int _x=_pos[v.first],_y=_pos[v.second];
		G[_x].push_back(_y),G[_y].push_back(_x);
	}
	ll _ans=0;
	for(int i=0;i<=59;i++){
		int _flag0=0;
		int _flag1=0;
		for(int j=0;j<20;j++){
			int _ida=i*60+j*3+1;
			int _idb=i*60+j*3+2;
			int _idc=i*60+j*3+3;
			for(auto v:G[_idc]){
				if(v==_ida)_flag1=1;
				if(v==_idb)_flag0=1;
			}
		}
		if(_flag1)_ans|=(1ll<<i);
		if(_flag0)_ans=_ans;
	}
	for(int i=0;i<=5000;i++)G[i].clear();
	return _ans;
}
```


对于这种通信题，一个非常重要的解题关键在于两方都知道对方的策略，节点的编号和图的结构都是很重要的信息，需要好好利用。
