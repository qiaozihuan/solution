提供一种没什么思维含量但代码恶心的做法，本人写了 6 个 kb，如果不想写可以不看。当然也有可能是做法没有问题我实现太烂了。

考虑什么样的船会撞上。显然如果两艘船会相撞，必然有在任意它们还活着的时刻，它们两点所确定的直线平行或重合于直线 $x=0$ 或 $y=0$ 或 $y=x$ 或 $y=-x$，并且它们的行驶方向与这条直线方向相符合。

首先我们可以 $O(N^3)$ 地去做。具体来说，每次枚举两艘还活着的船，判断它们是否会相撞及相撞时间，如果找不到会相撞的就退出，找到了就在所有相撞时间中取最小值，模拟出来哪些船会撞上。最多做 $O(N)$ 轮，每次复杂度 $O(N^2)$，故总复杂度为 $O(N^3) $。

这个做法可以优化到 $O(N^2 \log N)$。记 N 为北方向，S 为南方向，W 为西方向，E 为东方向。对于 N-S，N-W，N-E，S-W，S-E，W-E 六种相撞可能，每一种开 $O(N)$ 个 set。对于每一艘船，以 N 方向为例，若它的点为 $(x,y)$，把它分别塞入 N-S 的第 $y$ 个 set 里，N-W 的第 $x+y$ 个 set 里，N-E 的第 $x-y$ 个 set 里，由于值域很大，这里要离散化。之后你寻找两艘船是否相撞及相撞时间的过程就可以优化成你枚举每一个船，然后在对应的三个 set 里分别 lower_bound 一个第一个与他相撞的船。这样就把每一轮复杂度优化到了 $O(N \log N) $。

考虑正解。显然我们需要支持删除元素的操作。如果我们要把每一艘船的信息都算出来，那要么每次要重新算一遍，要么删除元素时复杂度不能接受。于是我们对于每一个 set，只算其中可能成为答案的船的信息。我们以 S-E 的某一条直线的 set 为例：

![](https://cdn.luogu.com.cn/upload/image_hosting/mcixdfsq.png)

发现第 3 艘、第 4 艘、第 5 艘船全部会和第 6 艘配对，但显然第 5 艘的答案一定比第 3 艘、第 4 艘小。

所以对于一个连续的向东段，我们只计算最后一个就行了。

对于 S-E 情况，刚开始先处理一遍，把所有连续向东段的最后一个的答案连同编号扔进优先队列里。

然后每次取出优先队列队首元素，考虑到有可能有三艘甚至四艘的船同时相撞，我们先只是把元素记录下来，从优先队列里删除，而不从 set 里删除。之后一直删队首直到队首的时间大于当前时间。

然后把刚才记录的那些船在 set 里删除。仍以 S-E 为例，如果船为 E，那么删除它会更新答案当且仅当它在 set 里的上一个为 E 且下一个为 S。如果船为 S，它会更新答案其实也是上一个为 E 且下一个为 S。可以结合上面的图来理解。之后，把新得到的可能成为最小值的答案扔进优先队列即可。非 S-E 情况也类似去做即可。总时间复杂度显然为 $O(n \log n)$。

代码（写的太烂了轻喷）


```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<set>
#include<unordered_map>
#include<queue>
#include<vector>
#define int long long
#define pr pair<int,int> 
#define ppr pair<int,pr> 
#define is insert
#define mkp make_pair
#define it set<pr >::iterator
#define mkpid(a,b) a<b?mkp(a,b):mkp(b,a)
using namespace std;
const int N=1e6+10;
const int inf=0x3f3f3f3f3f3f3f3f;
int n,m,s,l,way[100],X[N],Y[N],OP[N],TPLS;
bool book[N];
unordered_map<int,int>LS;
set<pr >NS[N],WE[N],NW[N],NE[N],SW[N],SE[N];
//set<ppr>NST[N],WET[N],NWT[N],NET[N],SWT[N],SET[N];
priority_queue<ppr,vector<ppr>,greater<ppr> >q;
vector<int>now;
int ls(int x)
{
	if(!LS[x])
		LS[x]=++TPLS;
	return LS[x];
}
inline int read()
{
	char x=getchar();
	int ans=0,f=1;
	while(x<'0'||x>'9')
	{
		if(x=='-')
			f=-f;
		x=getchar();
	}
	while(x>='0'&&x<='9')
	{
		ans=(ans<<1)+(ans<<3)+(x^48);
		x=getchar();
	}
	return ans*f;
}
inline int buildway()
{
	char x=getchar();
	while(!way[(int)x])
		x=getchar();
	return way[(int)x];
}
void outpr(pr a)
{
	cout<<"VAL"<<a.first<<" "<<"ID"<<a.second<<endl;
}
void buildsmway(set<pr>a)
{
	for(it p=a.begin();p!=a.end();p++)
	{
		int val=p->first,id=p->second;
		if(!(OP[id]&1))
		{
			it p2=p;
			p2++;
			if(p2!=a.end()&&OP[p2->second]!=OP[id])
			{
				q.push(mkp((p2->first-val)>>1,mkpid(id,p2->second)));
//				cout<<"   "<<id<<" "<<p2->second<<endl;
			}
		}
	}
}
void build_l(set<pr>a)
{
	for(it p=a.begin();p!=a.end();p++)
	{
		int val=p->first,id=p->second;
		if(OP[id]>2)
		{
			it p2=p;
			p2++;
			if(p2!=a.end()&&OP[p2->second]!=OP[id])
			{
				q.push(mkp(p2->first-val,mkpid(id,p2->second)));
//				cout<<id<<" "<<p2->second<<endl;
			}
		}
	}
}
void buildl_(set<pr>a)
{
	if(a.empty())
		return ;
	it p=a.end();
	p--;
	while(1)
	{
		int val=p->first,id=p->second;
		if(OP[id]>2)
		{
			it p2=p;
			p2--;
			if(p!=a.begin()&&OP[p2->second]!=OP[id])
			{
				q.push(mkp(val-p2->first,mkpid(id,p2->second)));
//				cout<<id<<" "<<p2->second<<endl;
			}
		}
		if(p==a.begin())
			break;
		p--;
	}
}
ppr buildmi(set<ppr>a)
{
	while(!a.empty())
	{
		ppr p=*a.begin();
		int x=p.second.first,y=p.second.second;
		if(book[x]||book[y])
		{
			a.erase(a.begin());
			continue;
		}
		return p;
	}
	return mkp(inf,mkp(inf,inf));
}
void delsm(set<pr>&a,int val,int id)
{
	it suf,pre;
	pre=suf=a.find(mkp(val,id));
	if(pre==a.end())
		return ;
	if(pre--!=a.begin()&&++suf!=a.end())
	{
		if(!(OP[id]&1))
		{
			if(OP[suf->second]!=OP[id]&&OP[pre->second]==OP[id])
				q.push(mkp((suf->first-pre->first)>>1,mkpid(suf->second,pre->second)));
		}
		else
		{
			if(OP[suf->second]==OP[id]&&OP[pre->second]!=OP[id])
				q.push(mkp((suf->first-pre->first)>>1,mkpid(suf->second,pre->second)));
		}
	}
	a.erase(mkp(val,id));
}
void del_l(set<pr>&a,int val,int id)
{
	it suf,pre;
//	cout<<"SIZ"<<a.size()<<endl;
//	cout<<val<<" "<<id<<endl;
	pre=suf=a.find(mkp(val,id));
	if(pre==a.end())
		return ;
	if(pre--!=a.begin()&&++suf!=a.end())
	{
//		outpr(*pre);
//		outpr(*suf);
		if(OP[id]>2)
		{
			if(OP[suf->second]!=OP[id]&&OP[pre->second]==OP[id])
				q.push(mkp(suf->first-pre->first,mkpid(suf->second,pre->second)));
		}
		else
		{
			if(OP[suf->second]==OP[id]&&OP[pre->second]!=OP[id])
				q.push(mkp(suf->first-pre->first,mkpid(suf->second,pre->second)));
		}
	}
	a.erase(mkp(val,id));
}
void dell_(set<pr>&a,int val,int id)
{
	it suf,pre;
	pre=suf=a.find(mkp(val,id));
	if(pre==a.end())
		return ;
	if(pre--!=a.begin()&&++suf!=a.end())
	{
		if(OP[id]>2)
		{
			if(OP[suf->second]==OP[id]&&OP[pre->second]!=OP[id])
				q.push(mkp(suf->first-pre->first,mkpid(suf->second,pre->second)));
		}
		else
		{
			if(OP[suf->second]!=OP[id]&&OP[pre->second]==OP[id])
				q.push(mkp(suf->first-pre->first,mkpid(suf->second,pre->second)));
		}
	}
	a.erase(mkp(val,id));
}
bool gettop()
{
	while(!q.empty())
	{
		ppr a=q.top();
		if(book[a.second.second]||book[a.second.first])
		{
			q.pop();
			continue;
		}
		return true;
	}
	return false;
}
signed main()
{
	n=read();
	way['N']=1;
	way['S']=2;
	way['W']=3;
	way['E']=4;
	for(int i=1;i<=n;i++)
	{
		int x,y,op;
		x=X[i]=read(),y=Y[i]=read(),op=OP[i]=buildway();
		if(op==1)
		{
			NS[ls(x)].is(mkp(y,i)); NW[ls(x+y)].is(mkp(x,i)); NE[ls(x-y)].is(mkp(x,i));
		}
		if(op==2)
		{
			NS[ls(x)].is(mkp(y,i)); SW[ls(x-y)].is(mkp(x,i)); SE[ls(x+y)].is(mkp(x,i));
		}
		if(op==3)
		{
			WE[ls(y)].is(mkp(x,i)); NW[ls(x+y)].is(mkp(x,i)); SW[ls(x-y)].is(mkp(x,i));
		}
		if(op==4)
		{
			WE[ls(y)].is(mkp(x,i)); NE[ls(x-y)].is(mkp(x,i)); SE[ls(x+y)].is(mkp(x,i));
		}
	}
	for(int i=1;i<=TPLS;i++)
	{
		buildsmway(NS[i]);
		buildsmway(WE[i]);
		build_l(NE[i]);
		build_l(SE[i]);
		buildl_(NW[i]);
		buildl_(SW[i]); 
	}
	q.push(mkp(inf,mkp(0,0)));
	while(!q.empty())
	{
		gettop();
		int tim=q.top().first;
//		cout<<tim<<endl;
		if(tim==inf)
			break;
		now.clear();
		while(true)
		{
			gettop();
			ppr TOP=q.top();
			if(TOP.first==tim)
			{
				now.push_back(TOP.second.first);
				now.push_back(TOP.second.second);
				q.pop();
			}
			else
				break;
		}
		for(int i:now)
		{
			if(!book[i])
			{
//				cout<<"I"<<i<<endl;
				book[i]=1;
				int x=X[i],y=Y[i];
				if(OP[i]==1)
				{
//					cout<<"LS:"<<ls(x-y)<<endl;
					delsm(NS[ls(x)],y,i); dell_(NW[ls(x+y)],x,i); del_l(NE[ls(x-y)],x,i);
				}
				if(OP[i]==2)
				{
					delsm(NS[ls(x)],y,i); dell_(SW[ls(x-y)],x,i); del_l(SE[ls(x+y)],x,i);
				}
				if(OP[i]==3)
				{
					delsm(WE[ls(y)],x,i); dell_(NW[ls(x+y)],x,i); dell_(SW[ls(x-y)],x,i);
				}
				if(OP[i]==4)
				{
//					cout<<"LS:"<<ls(x-y)<<endl;
					delsm(WE[ls(y)],x,i); del_l(NE[ls(x-y)],x,i); del_l(SE[ls(x+y)],x,i);
				}
			}
		}
	}
	for(int i=1;i<=n;i++)
	{
		if(!book[i])
			printf("%lld\n",i);
	}
}
```
