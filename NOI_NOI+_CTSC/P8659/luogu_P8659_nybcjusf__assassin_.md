题目：[P8659](https://www.luogu.com.cn/problem/P8659)\
前置知识：[P3835](https://www.luogu.com.cn/problem/P3835)\
加强：[P5350](https://www.luogu.com.cn/problem/P5350)

# 正片：

在看到这道题时的第一眼，我就感觉跟 [P5350](https://www.luogu.com.cn/problem/P5350) 的操作 $4$ 很像，便确定了的算法：可持久化平衡树。对于这种序列问题的平衡树，可以使用 FHQ 来实现。

对于操作一，每次把区间 $[L,R]$ 分裂出来，整体的懒标记加上 $d$。

:::info[操作一]{open}
```cpp
cin>>l>>r>>d;
Spilt(root,r,L,R);
Spilt(L,l-1,L,p);
p=copyNode(p);
add_tag(p,d);
root=Merge(Merge(L,p),R);
```
:::

对于操作二，因为区间 $[L_1,R_1]$ 和 $[L_2,R_2]$ 有重合，所以得先将区间 $[L_2,R_2]$ 分出来，复制到一个临时节点上进行保存，合并后将 $[L_1,R_1]$ 分出来，用原先复制的节点代替 $[L_1,R_1]$ 来合并。

:::info[操作二]{open}
```cpp
cin>>l>>r>>ll>>rr;
Spilt(root,rr,L,R);
Spilt(L,ll-1,L,p1);
p=copyNode(p1);
root=Merge(Merge(L,p1),R);
Spilt(root,r,L,R);
Spilt(L,l-1,L,p2);
root=Merge(Merge(L,p),R);
```
:::

对于操作三，和其他题目一样，将区间 $[L,R]$ 分出来，输出其子树的权值总和，最后合并即可。

:::info[操作三]{open}
```cpp
cin>>l>>r;
Spilt(root,r,L,R);
Spilt(L,l-1,L,p);
cout<<sum[p]<<"\n";
root=Merge(Merge(L,p),R);
```
:::

重点：对于这种有复制节点的树，可以采用重构来节省空间，以防止 MLE。

:::info[重构]{open}
```cpp
if(cnt>3000000){
  xi=0;
  dfs(root);
  root=cnt=0;
  root=build(1,n);
}
```
:::

最后加上 FHQ 基本的其他函数即可。

## AC 代码：

:::info[代码]
```cpp
#include<bits/stdc++.h>
//#define int long long
#define lss ls[u]
#define rss rs[u]
using namespace std;
const int N=4e6+10;
long long x[N];
int ls[N],rs[N],size[N];
long long sum[N],ta[N];
long long b[3000010],n,m,root,cnt,xi;
int newNode(long long xx){
	cnt++;
	x[cnt]=xx;
	ls[cnt]=0;
	rs[cnt]=0;
	size[cnt]=1;
	sum[cnt]=xx;
	ta[cnt]=0;
	return cnt;
}
int copyNode(int u){
	cnt++;
	x[cnt]=x[u];
	ls[cnt]=lss;
	rs[cnt]=rss;
	size[cnt]=size[u];
	sum[cnt]=sum[u];
	ta[cnt]=ta[u];
	return cnt;
}
void Updata(int u){
	size[u]=size[lss]+1+size[rss];
	sum[u]=sum[lss]+x[u]+sum[rss];
}
void at(int u,long long xx){
    x[u]=(x[u]+xx);
    ta[u]=(ta[u]+xx);
    sum[u]=(sum[u]+(long long)size[u]*xx);
}
void push_down(int u){
    if(ta[u]){
        if(lss) lss=copyNode(lss);
        if(rss) rss=copyNode(rss);
    }
    if(ta[u]){
        if(lss) at(lss,ta[u]);
        if(rss) at(rss,ta[u]);
        ta[u]=0;
    }
}
void Spilt(int u,int k,int &L,int &R){
	if(u==0){
		L=R=0;
		return;
	}
	push_down(u);
	if(size[ls[u]]+1<=k){
		L=copyNode(u);
		Spilt(rs[L],k-size[ls[L]]-1,rs[L],R);
		Updata(L);
	}
	else{
		R=copyNode(u);
		Spilt(ls[R],k,L,ls[R]);
		Updata(R);
	}
}
int Merge(int L,int R){
	if(!L||!R) return L+R;
	if(rand()%(size[L]+size[R])<size[L]){
		push_down(L);
		L=copyNode(L);
		rs[L]=Merge(rs[L],R);
		Updata(L);
		return L;
	}
	else{
		push_down(R);
		R=copyNode(R);
		ls[R]=Merge(L,ls[R]);
		Updata(R);
		return R;
	}
}
int build(int l,int r){
	if(l>r) return 0;
	int mid=l+r>>1;
	int u=newNode(b[mid]);
	lss=build(l,mid-1);
	rss=build(mid+1,r);
	Updata(u);
	return u;
}
void dfs(int u){
	push_down(u);
	if(lss) dfs(lss);
	b[++xi]=x[u];
	if(rss) dfs(rss);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	srand(time(0));
	int c;
	cin>>c;
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>b[i];
	}
	root=build(1,n);
	while(m--){
		int op,l,r,ll,rr,f=0;
		int L,p1,p,p2,R;long long d;
		cin>>op;
		if(op==1){
			cin>>l>>r>>d;
			Spilt(root,r,L,R);
			Spilt(L,l-1,L,p);
			at(p,d);
			root=Merge(Merge(L,p),R);
		}
		if(op==2){
			cin>>l>>r>>ll>>rr;
			Spilt(root,rr,L,R);
			Spilt(L,ll-1,L,p1);
			p=copyNode(p1);
			root=Merge(Merge(L,p1),R);
			Spilt(root,r,L,R);
			Spilt(L,l-1,L,p2);
			root=Merge(Merge(L,p),R);
		}
		if(op==3){
			cin>>l>>r;
			Spilt(root,r,L,R);
			Spilt(L,l-1,L,p);
			cout<<sum[p]<<"\n";
			root=Merge(Merge(L,p),R);
		}
		if(cnt>3000000){
			xi=0;
			dfs(root);
			root=cnt=0;
			root=build(1,n);
		}
	}
	return 0;
}
```
:::
