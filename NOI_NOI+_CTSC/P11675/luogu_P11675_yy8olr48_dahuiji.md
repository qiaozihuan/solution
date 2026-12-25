[原题链接](https://www.luogu.com.cn/problem/P11675)

~~人生中第一次写题解~~

首先，容易证明，答案路线一定由一条沿 $y$ 轴线段，一条沿 $x$ 轴线段，以及一条斜插线段组成（两点之间直线最短）

我们看图分析：图中黑色线条为摄影视线，橙色区域为可通行部分，白色为不可通行部分。均为四边形。
不难发现可以维护可通行部分，或者不可通行部分的每个四边形。这里选择维护可通行部分（以下简称块）~~但貌似另一种会更好写~~
![](https://cdn.luogu.com.cn/upload/image_hosting/fqvl5gpu.png)

对于每个块，我们需要维护其在每个坐标轴的上下端点，及通过其的最小 $ans$ 。具体维护方式下面会讲。

---


对于新增一条摄影视线，有以下情况：

情况 $1$ , $2$ ：
![](https://cdn.luogu.com.cn/upload/image_hosting/b12p8hzk.png)
图中蓝线为新增，浅蓝区为新增后块。可以看到， $1$、新增线段可能导致旧块整块被删除。不难发现，当新增线段一段点位于一块上端点之上，另一端点位于一块下端点之下时，这块需要删除。

$2$、新增线段可能造成块端点更新。具体存在 $4$ 种不同情况，包括 $x$ 坐标位于两端点区间内时更新 $x$ 轴下端点（ $y$ 坐标位于本块 $y$ 轴下端点之下），更新 $x$ 轴上端点（ $y$ 坐标位于本块 $y$ 轴上端点之上）； $y$ 坐标位于两端点区间内时更新 $y$ 轴下端点（ $x$ 坐标位于本块 $x$ 轴下端点之下），更新 $y$ 轴上端点（ $x$ 坐标位于本块 $x$ 轴上端点之上）。一条新增最多造成 $2$ 个块端点更新

这两种情况可能同时存在。

情况 $3$ ：
![](https://cdn.luogu.com.cn/upload/image_hosting/tfbgtvzu.png)
图中绿线为新增。可以发现，绿线将原来的一个区间一分为二。此时这条线不会再满足情况 $1$ 或情况 $2$ 。

情况 $4$ ：与任何块均无交，不造成任何影响。



---

情况讨论完了，现在来讲讲怎么维护。
对于线段的两端点，很容易想到需要一种数据结构快速确定其属于哪块。考虑开两个 ```set< pair<int,int> >``` 。 ```first``` 存每一块在该维度的上端点， ```second``` 存块号。然后完成上述操作即可。

对于维护合法答案，我们对每一种块都定一个唯一编号，并搞一个优先队列维护最优答案。当块被更改，则将其编号标记。每次取优先队列队头第一个未被标记的 $ans$ 即可。

对于答案计算，枚举贴边走两种情况，以及走对角线两种情况。注意特判起点、终点在该块内情况。


---

时间复杂度： $O(n \log n)$ 

证明：对于每一条新增摄影视线，最多删去一块，产生两块。最多同时存在块数量为 $n$ ，最多总计存在过 $2n$ 块。每一块复杂度 $\log n$ 。


---
思路不难代码写死。调了好久才调出来。

~~码风奇丑，不要嘲笑~~
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define pii pair<ll,ll>
ll n,t;
ll x,y;
ll sj[301100],qx[301100],qy[301100];//输入
ll cnt=0,jant=0;
struct z{
	ll xl,xr,yl,yr;//块两坐标轴上下端点
	ll abh;//该块ans编号
}sr[600005];//块
pii jpl;
set< pii > jxr,jyr;//维护块上端点以及块编号
priority_queue< pii > q;//维护ans
bool cz[600005];//记录该ans是否被标记
ll pf(ll a){
	return a*a;
}
ll jdz(ll a){
	if(a<0)return -a;
	return a;
}
void qans(ll i){//对于新块计算ans
	ll jans=1000000000000000000;
	if(x>=sr[i].xl&&x<=sr[i].xr&&y>=sr[i].yl&&y<=sr[i].yr)jans=(ll)(sqrt(pf(x)+pf(y)));
	if(x>=sr[i].xl&&x<=sr[i].xr)jans=min(jans,min((ll)(sqrt(pf(x)+pf(jdz(sr[i].yl))))+jdz(sr[i].yl-y),(ll)(sqrt(pf(x)+pf(jdz(sr[i].yr))))+jdz(sr[i].yr-y)));
	if(y>=sr[i].yl&&y<=sr[i].yr)jans=min(jans,min((ll)(sqrt(pf(y)+pf(jdz(sr[i].xl))))+jdz(sr[i].xl-x),(ll)(sqrt(pf(y)+pf(jdz(sr[i].xr))))+jdz(sr[i].xr-x)));
	jans=min(jans,(ll)(sqrt(pf(jdz(sr[i].xr))+pf(jdz(sr[i].yr))))+jdz(sr[i].xr-x)+jdz(sr[i].yr-y));
	jans=min(jans,(ll)(sqrt(pf(jdz(sr[i].xl))+pf(jdz(sr[i].yr))))+jdz(sr[i].xl-x)+jdz(sr[i].yr-y));
	jans=min(jans,(ll)(sqrt(pf(jdz(sr[i].xr))+pf(jdz(sr[i].yl))))+jdz(sr[i].xr-x)+jdz(sr[i].yl-y));
	jans=min(jans,(ll)(sqrt(pf(jdz(sr[i].xl))+pf(jdz(sr[i].yl))))+jdz(sr[i].xl-x)+jdz(sr[i].yl-y));
	jant++;
	cz[sr[i].abh]=1;//将旧ans标记
	sr[i].abh=jant;
	jpl.first=-jans;
	jpl.second=jant;
	q.push(jpl);
	return;
}
int main(){
	cin>>n>>t>>x>>y;
	for(ll i=1;i<=n;i++)cin>>sj[i]>>qx[i]>>qy[i];
	cnt++;
	jant++;
	sr[cnt].xl=0;
	sr[cnt].yl=0;
	sr[cnt].xr=1000005;
	sr[cnt].yr=1000005;
	sr[cnt].abh=jant;//初始化：全场随便走
	jpl.first=-int(sqrt(pf(x)+pf(y)));
	jpl.second=1;
	q.push(jpl);//初始化ans：起点终点连线
	jpl.first=1000005;
	jpl.second=1;
	jxr.insert(jpl);//初始化区间入set
	jyr.insert(jpl);
	ll jt=0;
	for(ll i=1;i<=n;i++){
		while(jt<sj[i]){//输出前序时间答案
			if(q.empty())break;
			pii jl=q.top();
			while(cz[jl.second]==1){
				q.pop();
				jl=q.top();
			}
			jt++;
			cout<<-jl.first<<endl;
		}
		set< pii >::iterator jjx,jjy;
		jpl.first=qx[i];
		jpl.second=0;
		jjx=jxr.lower_bound(jpl);
		jpl.first=qy[i];
		jpl.second=0;
		jjy=jyr.lower_bound(jpl);
		ll jx=jjx->second,jy=jjy->second;
		if(jx==jy){
			if(qx[i]<=sr[jx].xl&&qy[i]<=sr[jy].yl)continue;
			if(qx[i]>sr[jx].xl&&qy[i]>sr[jy].yl){//切区间情况（情况3）
				cnt++;
				sr[cnt].xl=sr[jx].xl;
				sr[cnt].yl=sr[jx].yl;
				sr[jx].xl=sr[cnt].xr=qx[i];
				sr[jx].yl=sr[cnt].yr=qy[i];
				qans(jx);
				qans(cnt);
				jpl.first=sr[cnt].xr;
				jpl.second=cnt;
				jxr.insert(jpl);
				jpl.first=sr[cnt].yr;
				jpl.second=cnt;
				jyr.insert(jpl);
				continue;
			}
		}
		if(qx[i]>sr[jx].xl){//情况2
			if(qy[i]>sr[jx].yr){
				jxr.erase(jjx);
				sr[jx].xr=qx[i];
				qans(jx);
				jpl.first=sr[jx].xr;
				jpl.second=jx;
				jxr.insert(jpl);
			}
			else{
				sr[jx].xl=qx[i];
				qans(jx);
			}
		}
		if(qy[i]>sr[jy].yl){//情况2
			if(qx[i]>sr[jy].xr){
				jyr.erase(jjy);
				sr[jy].yr=qy[i];
				qans(jy);
				jpl.first=sr[jy].yr;
				jpl.second=jy;
				jyr.insert(jpl);
			}
			else{
				sr[jy].yl=qy[i];
				qans(jy);
			}
		}
		jpl.first=qx[i];
		jpl.second=0;
		jjx=jxr.lower_bound(jpl);
		if(jjx!=jxr.begin())jjx--;
		while(1){//情况1:从本块向下遍历，找不合法块并删去
			jx=jjx->second;
			if(sr[jx].xr<qx[i]&&sr[jx].yl>qy[i]){
				jxr.erase(jjx);
				cz[sr[jx].abh]=1;
				jpl.first=sr[jx].yr;
				jpl.second=jx;
				jyr.erase(jpl);
				}
			else break;
			jpl.first=qx[i];
			jpl.second=0;
			jjx=jxr.lower_bound(jpl);
			jjx--;
		}
		jpl.first=qy[i];
		jpl.second=0;
		jjy=jyr.lower_bound(jpl);
		if(jjy!=jyr.begin())jjy--;
		while(1){//情况1
			jy=jjy->second;
			if(sr[jy].yr<qy[i]&&sr[jy].xl>qx[i]){
				jyr.erase(jjy);
				cz[sr[jy].abh]=1;
				jpl.first=sr[jy].xr;
				jpl.second=jy;
				jxr.erase(jpl);
			}
			else break;
			jpl.first=qy[i];
			jpl.second=0;
			jjy=jyr.lower_bound(jpl);
			jjy--;
		}
	}
	while(jt<t){//输出剩余部分
		if(q.empty())break;
		pii jl=q.top();
		while(cz[jl.second]==1){
			q.pop();
			jl=q.top();
		}
		jt++;
		cout<<-jl.first<<endl;
	}
	return 0;
}
```
