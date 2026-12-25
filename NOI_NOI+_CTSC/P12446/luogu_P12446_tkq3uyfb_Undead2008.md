[COTS 2025 题解合集](https://www.luogu.com.cn/article/dupadkce)

写了一坨思路自己都读不懂，不如直接说做法：

先搞个单调栈求出每个元素左边第一个比它大的元素和右边第一个比他大的元素，具体步骤如代码所示：

```cpp
int Ask(int u,int v){
	cout<<"? "<<u<<' '<<v<<endl;
	int I;
	cin>>I;
	return I;
}
{//下面是单调栈
  for(int i=1;i<=n;i++){
    while(Tp&&Ask(St[Tp],i)==St[Tp])
      Ne[St[Tp]]=i,Tp--;
    La[i]=St[Tp],St[++Tp]=i;
  }
}
```

知道这些就建大根笛卡尔树，询问区间的最大值 $x$ 直接求出。

询问的次大值一定是 $x$ 前驱的祖先或者 $x$ 后继的祖先，考虑到要求出这两条链上元素的一个完整的序，就归并这两条链，比较第一条链的元素 $L$ 和第二条链的元素 $R$ 的时候只需要询问 $(L,R)$ 即可得知 $L$ 和 $R$ 的相对大小。

这题就做完了，总询问次数为 $4n$。

贴一下代码：

```cpp
#include"bits/stdc++.h"
#ifdef REANI
	#include"windows.h"
	using namespace std;
	void SetMemoryLimit(SIZE_T MB){
		HANDLE job=CreateJobObject(NULL,NULL);
		assert(job!=NULL);
		JOBOBJECT_EXTENDED_LIMIT_INFORMATION info={0};
		info.BasicLimitInformation.LimitFlags=JOB_OBJECT_LIMIT_PROCESS_MEMORY;
		info.ProcessMemoryLimit=MB;
		assert(SetInformationJobObject(job,JobObjectExtendedLimitInformation,&info,sizeof(info))&&AssignProcessToJobObject(job,GetCurrentProcess()));
	}
#else
	using namespace std;
#endif
const int maxn = 600;
int n,q,a[maxn];
int St[maxn],Tp;
int La[maxn],Ne[maxn],De[maxn],E[maxn][maxn];
int Ask(int u,int v){
	#ifdef REANI
		assert(u<v);
		int Mx=-1,dMx=-1;
		for(int i=u;i<=v;i++)
			if(Mx==-1||a[Mx]<a[i])
				Mx=i;
		for(int i=u;i<=v;i++)
			if(i!=Mx&&(dMx==-1||a[dMx]<a[i]))
				dMx=i;
		return dMx;
	#else
		cout<<"? "<<u<<' '<<v<<endl;
		int IndI;
		cin>>IndI;
		return IndI;
	#endif
}
void Mark(int l,int r,int Dep){
	int p=-1;
	for(int i=l;i<=r;i++)
		if(La[i]<l&&Ne[i]>r)
			p=i;
	int u=p-1,v=p+1;
	vector<int>Tu(1,u),Tv(1,v);
	assert(Tu.size()==1&&Tv.size()==1);
	while(La[p]<u&&v<Ne[p]){
		int K=Ask(u,v);
		if(K==v){
			for(auto Fu:Tu)
				E[Fu][v]=v;
			u=La[u];
			if(La[p]<u){
				Tu.push_back(u);
				for(auto Fv:Tv)
					if(Fv!=v)
						E[u][Fv]=u;
			}
		}else{
			for(auto Fv:Tv)
				E[u][Fv]=u;
			v=Ne[v];
			if(v<Ne[p]){
				Tv.push_back(v);
				for(auto Fu:Tu)
					if(Fu!=u)
						E[Fu][v]=v;
			}
		}
	}
	while(La[p]<u){
		for(auto Fv:Tv)
			E[u][Fv]=u;
		u=La[u];
	}
	while(v<Ne[p]){
		for(auto Fu:Tu)
			E[Fu][v]=v;
		v=Ne[v];
	}
	De[p]=Dep;
	if(l<p)Mark(l,p-1,Dep+1);
	if(p<r)Mark(p+1,r,Dep+1);
}
int main(){
	#ifdef REANI
		SetMemoryLimit(512*1048576);
	#endif
	cin>>n,memset(E,-1,sizeof(E));
	#ifdef REANI
		for(int i=1;i<=n;i++)
			cin>>a[i];
	#endif
	for(int i=1;i<=n;i++){
		while(Tp&&Ask(St[Tp],i)==St[Tp])
			Ne[St[Tp]]=i,Tp--;
		La[i]=St[Tp],St[++Tp]=i;
	}
	for(int i=1;i<=Tp;i++)Ne[St[i]]=n+1;
	Mark(1,n,1);
	#ifndef REANI
		cout<<"!"<<endl;
	#endif
	cin>>q;
	for(int i=1,l,r,p;i<=q;i++){
		cin>>l>>r,p=-1;
		for(int j=l;j<=r;j++)
			if(p==-1||De[j]<De[p])
				p=j;
		int Ld=p==l?-1:p-1,Rd=p==r?-1:p+1;
		while(Ld!=-1&&La[Ld]>=l)Ld=La[Ld];
		while(Rd!=-1&&Ne[Rd]<=r)Rd=Ne[Rd];
		assert(Ld!=-1||Rd!=-1);
		int As=-1;
		if(Ld==-1)cout<<(As=Rd)<<endl;
		else if(Rd==-1)cout<<(As=Ld)<<endl;
		else assert(E[Ld][Rd]!=-1),cout<<(As=E[Ld][Rd])<<endl;
		#ifdef REANI
			assert(As==Ask(l,r));
		#endif
	}
}
```
