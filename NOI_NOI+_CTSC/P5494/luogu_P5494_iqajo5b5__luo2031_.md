[传送门](https://www.luogu.com.cn/problem/P5494)  
## 大意
初始时，给出一个可重集。  
五种操作：
>1. 将一个集的一个区间移动到新集中。  
>2. 将一个集合并到另一个集中。
>3. 向一个集中放入同种但数量不定的数。
>4. 查询一个集的一个区间中有几个数。
>5. 查询一个集中某排名上的数。

## 思路
使用权值线段树，转化成点改区查。  
权值线段树也是可以查排名的：  
如果左子树大小不到排名，去右子树找；否则去左子树找。   
当然，如果整棵树都不到排名，输出 `-1`。
```cpp
long long __rank(int& rot,int rk,int l,int r){
	__pup(rot);
	if(l==r)return l;//最底层了
	if(nds[nds[rot].ls].sum>=rk)return __rank(nds[rot].ls,rk,l,mid);//左子树
	return __rank(nds[rot].rs,rk-nds[nds[rot].ls].sum,mid+1,r);//右子树，记得 rank 要减去左子树大小
}long long rrank(int rk,int un){return __rank(roots[un],rk,1,n);}//调用这个
```
### 线段树分裂
如果分裂区间包含该节点，就将它复制到新节点，将原节点**置零**。不置零会 [WA 20pts](https://www.luogu.com.cn/record/261087655)。
```cpp
int __split(int L,int R,int l,int r,int& rot){
	if(!rot)return 0;//没得分裂了
	if(L>r||R<l)return 0;//不用分裂
	int n=++tot;
	nds[n]={0,0,0};
	if(L<=l&&r<=R){
		nds[n]=nds[rot];
		nds[rot]={0,0,0};//置零，否则 WA
	}else{
		if(L<=mid)nds[n].ls=__split(L,R,l,mid,nds[rot].ls);else nds[n].rs=0;//分裂左子树
		if(R>mid)nds[n].rs=__split(L,R,mid+1,r,nds[rot].rs);else nds[n].rs=0;//分裂右子树
		__pup(n);__pup(rot);//记得更新
	}
	return n;
}int split(int l,int r,int un){return roots[++num]=__split(l,r,1,n,roots[un]);}//调用这个
```
### 线段树合并
如果有一个空节点，则把待合并节点赋值为非空节点，否则更新权值并递归合并，节点 y 置零。  
```cpp
bool merge(int &x,int &y){
	if(!x||!y)
		x+=y;//其一是空节点
	else{
		nds[x].sum+=nds[y].sum;//更新权值
		merge(nds[x].ls,nds[y].ls);
		merge(nds[x].rs,nds[y].rs);//递归
		nds[y]={0,0,0};//置零
		y=0;//置零
	}
    //警示后人：不要试图用 pushup 更新
	return 1;
}
```
## 完整代码
```cpp
#include<bits/stdc++.h>
#define int long long//确实要开 long long
using namespace std;
struct node{
	int ls,rs;
	long long sum;
};
node nds[200000<<6];//好像只用开 200000<<5
int roots[200001];
int tot=0,num=1;
int n,m,op,p,x,y;
#define mid ((l+r)/2)//定义宏最好加括号
bool __pup(int p){
	if(!(nds[p].ls||nds[p].rs))return 0;//不用 pushup
	nds[p].sum=nds[nds[p].ls].sum+nds[nds[p].rs].sum;return 1;}
bool __add(int p,int v,int l,int r,int& rot){
	if(!rot)rot=++tot;
	nds[rot].sum+=v;
	if(l==r){
		return 1;
	}
	if(p<=mid)__add(p,v,l,mid,nds[rot].ls);
	else __add(p,v,mid+1,r,nds[rot].rs);
	__pup(rot);//这里要 pushup
	return 1;
}bool add(int p,int v,int un){return __add(p,v,1,n,roots[un]);}
bool merge(int &x,int &y){//merge 操作
	if(!x||!y)
		x+=y;
	else{
		nds[x].sum+=nds[y].sum;
		merge(nds[x].ls,nds[y].ls);
		merge(nds[x].rs,nds[y].rs);
		nds[y]={0,0,0};//重点：置零
		y=0;
	}//重点：不要 pushup
	return 1;
}
int __split(int L,int R,int l,int r,int& rot){
	if(!rot)return 0;
	if(L>r||R<l)return 0;
	int n=++tot;
	nds[n]={0,0,0};
	if(L<=l&&r<=R){
		nds[n]=nds[rot];
		nds[rot]={0,0,0};//重点：置零
	}else{
		if(L<=mid)nds[n].ls=__split(L,R,l,mid,nds[rot].ls);else nds[n].rs=0;
		if(R>mid)nds[n].rs=__split(L,R,mid+1,r,nds[rot].rs);else nds[n].rs=0;
		__pup(n);__pup(rot);//要更新
	}
	return n;
}int split(int l,int r,int un){return roots[++num]=__split(l,r,1,n,roots[un]);}
long long __rank(int& rot,int rk,int l,int r){//排名
	__pup(rot);//更新
	if(l==r)return l;//最底层
	if(nds[nds[rot].ls].sum>=rk)return __rank(nds[rot].ls,rk,l,mid);
	return __rank(nds[rot].rs,rk-nds[nds[rot].ls].sum,mid+1,r);
}long long rrank(int rk,int un){return __rank(roots[un],rk,1,n);}
long long __ask(int& rot,int l,int r,int L,int R){
	if(!rot)return 0ll;//空节点
	if(L>r||R<l)return 0ll;//越界
	if(L<=l&&r<=R)return nds[rot].sum;
	return __ask(nds[rot].ls,l,mid,L,R)+\
	__ask(nds[rot].rs,mid+1,r,L,R);
}long long ask(int l,int r,int un){return __ask(roots[un],1,n,l,r);}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		int a;
		cin>>a;
		add(i,a,1);//初始化
	}
	while(m--){
		cin>>op>>p>>x;
		if(op==0){
			cin>>y;
			split(x,y,p);
		}if(op==1)merge(roots[p],roots[x]);//merge 没有接口，要用 roots
		if(op==2){
			cin>>y;
			add(y,x,p);
		}if(op==3){
			cin>>y;
			cout<<ask(x,y,p)<<endl;
		}if(op==4){
			if(ask(1,n,p)<x)cout<<-1;
			else cout<<rrank(x,p);
			cout<<endl;
		}
	}
	return 0;//完结撒花
}
```
