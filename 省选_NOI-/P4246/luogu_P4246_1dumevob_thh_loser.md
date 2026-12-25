# P4246 [SHOI2008] 堵塞的交通 题解

[题目链接](https://www.luogu.com.cn/problem/P4246)

## 思路

首先暴力的思路是很显然的，疏通时用并查集维护，堵塞时直接全部重构即可。但是很明显时间是不够的，于是我们需要优化暴力。~~（因为太蒻了根本不会动态树所以只能使用暴力了）~~

我们发现时间复杂度瓶颈出现在重构并查集上，所以我们考虑用分块进行优化，对块内用并查集进行维护，且由于每次疏通都是相邻两点，我们可以考虑只将两个块的分界单独用数组记录连通性。每次重构时，块内我们只用将长度为 $\sqrt{n}$ 的区间进行重构，这样时间复杂度是可以接受的。

总而言之，对于一条路的疏通与堵塞操作，如果在块内则用并查集更新或重构，块间则用一个数组维护分界点连通性。

对于询问，我们考虑搜索，从一端出发，每次先判断是否与另一点连通，再分别搜向前一块最后一列的两个点和下一块的第一列两个点，每一块最多四个顶点，单次复杂度也是 $ O\left(\sqrt{n} \right) $。

## code
```c++14
#include<bits/stdc++.h>
using namespace std;
int c,len,sum;
int cl[350],tot;
int fa[200010];
bool edg[3][100010];
int vis[3][100010];
stack<pair<int,int> >sta[350];
void build(){//预处理分块 
	int cd=0;
	while(cd<=c){
		tot++;
		cd+=len;
		cl[tot]=cd;
		if(c<=len+cd){
			cl[++tot]=c;
			return;
		}
	}
}
int gc(int x){return lower_bound(cl+1,cl+tot+1,x)-cl;}//找到在哪一块中 
int gf(int x){return (fa[x]==x?x:fa[x]=gf(fa[x]));}//并查集 
void rebuild(int clas,int id1,int id2){//对于块内的重构 
	if(id1>id2)swap(id1,id2);
	for(int i=cl[clas-1]+1;i<=cl[clas];i++)fa[i]=i;
	for(int i=cl[clas-1]+1;i<=cl[clas];i++)fa[i+c]=i+c;
	stack<pair<int,int> >rec;//储存边 
	while(!sta[clas].empty()){
		if(sta[clas].top().first==id1&&sta[clas].top().second==id2){//要删掉的边 
			sta[clas].pop();
		}
		else{
			rec.push(sta[clas].top());
			int fu=gf(sta[clas].top().first),fv=gf(sta[clas].top().second);
			sta[clas].pop();
			if(fu!=fv)fa[fu]=fv;
		}
	}
	sta[clas]=rec;
}
bool asdfghjkl(int do1,int c1,int do2){//深搜判断连通性 
	if(gf(do1)==gf(do2))return 1;
	int k=do1/c;
	vis[k+1][do1-k*c]=sum;
	bool ans=0;
	if(gf(cl[c1-1]+1)==gf(do1)&&edg[1][cl[c1-1]]&&c1!=1&&vis[1][cl[c1-1]]!=sum)ans|=asdfghjkl(cl[c1-1],c1-1,do2);
	if(ans)return 1;
	if(gf(cl[c1-1]+1+c)==gf(do1)&&edg[2][cl[c1-1]]&&c1!=1&&vis[2][cl[c1-1]]!=sum)ans|=asdfghjkl(cl[c1-1]+c,c1-1,do2);
	if(ans)return 1;
	if(gf(cl[c1])==gf(do1)&&edg[1][cl[c1]]&&c1!=tot&&vis[1][cl[c1]+1]!=sum)ans|=asdfghjkl(cl[c1]+1,c1+1,do2);
	if(ans)return 1;
	if(gf(cl[c1]+c)==gf(do1)&&edg[2][cl[c1]]&&c1!=tot&&vis[2][cl[c1]+1]!=sum)ans|=asdfghjkl(cl[c1]+1+c,c1+1,do2);
	return ans;
	//搜索四个顶点 
}
int main(){
//	freopen("trac.in","r",stdin);
//	freopen("trac.out","w",stdout);
	scanf("%d",&c);
	for(int i=1;i<=c;i++)fa[i]=i; 
	for(int i=1;i<=c;i++)fa[i+c]=i+c;
	len=sqrt(c);
	build();
	while(1){
		string s;
		int ri,ci,rri,cci;
		cin>>s;
		if(s[0]=='E')break;
		scanf("%d%d%d%d",&ri,&ci,&rri,&cci);
		if(ci>cci){
			swap(ri,rri);
			swap(ci,cci);
		}
		int dot1=ci+(ri-1)*c,dot2=cci+(rri-1)*c;
		int clas1=gc(ci),clas2=gc(cci);
		if(s[0]=='O'){
			if(clas1!=clas2)edg[ri][ci]=1;
			else{
				int fu=gf(dot1),fv=gf(dot2);
				if(fu!=fv)fa[fu]=fv;
				sta[clas1].push(make_pair(dot1,dot2));
			}
		}
		else if(s[0]=='C'){
			if(clas1!=clas2){
				edg[ri][ci]=0;//edg表示块间分界处的连通性 
			}
			else{
				rebuild(clas1,dot1,dot2);//块内则重构 
			}
		}
		else{
			sum++;
			cout<<(asdfghjkl(dot1,clas1,dot2)?("Y\n"):("N\n"));
		}
	}
	return 0;
}
```
