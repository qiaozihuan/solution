| 时间限制 | 空间限制 | 链接 |
| :----------: | :----------: | :----------: |
| 2.00s | 256.00MB | [link](https://www.luogu.com.cn/problem/P10281) |

**【声明】**

由于不够完善的 Katex，本文中的所有几何图像均在 [Geogebra](https://geogebra.org/) 上完成制作。

本题解对应的 Classroom 代码：[AQEA XW23](https://www.geogebra.org/classroom/aqeaxw23)。

**【题意简述】**

我们在数轴上有 $n$ 条线段，每条线段有三个参数 $l_i,r_i,k_i$，表示这是一条从 $l_i$ 到 $r_i$ 的线段。对于每条线段 $i$，请求出与其重叠部分长度大于等于 $k_i$ 的线段条数。

数据范围：$1\le n\le 2\times 10^5,1\le l_i<r_i\le 10^9,1\le k_i\le r_i-l_i$。

**【做法分析】**

由于二维平面的优越性，我们规定一个区间 $[l_i,r_i]$ 对应点 $(l_i,r_i)$。

我们先考虑一个区间可以落在怎样的位置上：

+ 区间对应的点必然落在主对角线以上，这是因为 $l<r$。
+ 区间对应的点必定落在左端点边界及右端点边界的右下方，这是因为 $l,r\le 10^9$，图例中 $10^9$ 被缩小为 $10$。

让我们不妨考虑能符合 $(l_i,r_i,k_i)$ 这一线段条件的区域。请观察 Geogebra 上给出的图示，我们可以发现符合条件的区域大致可以分为四个部分：

+ 区域 A：在这个区域内的线段完全覆盖线段 $i$，必然符合。
+ 区域 B：在这个区域内的线段的左端点最右在线段 $i$ 右端点左侧 $k_i$ 的位置，符合。
+ 区域 C：在这个区域内的线段的右端点最左在线段 $i$ 左端点右侧 $k_i$ 的位置，符合。
+ 区域 D：在这个区域内的线段的长度至少为 $k_i$，且被线段 $i$ 完全覆盖，符合。

![图例](https://cdn.luogu.com.cn/upload/image_hosting/jre3hqte.png)

这些直线分别是 $x=l_i,y=r_i,x=l_i+k,y=r_i-k,y=x+k_i$，你可以在 Classroom 中拖动滑动条来测试。如图是 $(2,8,2)$ 所对应的区域。

接着，请考虑如何查询对应的点的数量。直接求出是不易的，我们注意到可以用整体减空白。换而言之，用“分界线3”、“左端点边界”和“右端点边界”围成的三角形中点的个数减去右上角及左下角剩下的两块中点的个数。

我们考虑维护每一条与主对角线平行的直线上的点的个数，这样“整体”的点的个数是容易用数据结构求出的。接着我们考虑如何求出“空白”的点的个数，以下面空白三角为例，我们按照 $(l_i+k_i)$ 从小到大处理每个询问，然后按 $r_i$ 从小到大把 $(l_i,r_i)$ 加入数据结构，然后用相同于“整体”的方式求出即可。

数据结构可以选取动态开点线段树，也可以使用树状数组。我们在这里选取树状数组，但其需要解决值域不够存的问题。

提供一个小 Trick：我们用 `unordered_map` 存储树状数组，这可以节省空间。

这个做法的时间复杂度和空间复杂度均是 $O(nw)$，其中 $w=30$，是值域的对数。

然而 `unordered_map` 具有非常差的常数，这导致时间复杂度正确的算法无法通过。我们在做这个问题时的空间略有结余，此处可以再使用一个 Trick：我们在 `unordered_map` 初始化后规定一个参数 `ump.max_load_factor`。这个参数越小，就会使用越多的空间换取越优的时间。我的代码中取到了 $0.3$，可以通过本题。

**【代码示例】**

对于树状数组实现：

```cpp
#include<bits/stdc++.h>
using namespace std;

#define MAXN 200005 

struct BT{
	const int sz=1000000001;
	unordered_map<int,int> t;
	int sum;
	BT(){
		sum=0;
		t.max_load_factor(0.3);
	}
	void clear(){
	    t.clear(); sum=0;
		t.max_load_factor(0.3);
	}
	static int lowbit(int x){
		return x&(-x);
	}
	void add(int pos,int x){
		sum+=x;
		while(pos<=sz){
			t[pos]+=x;
			pos+=lowbit(pos);
		}
		return;
	}
	inline int query(int pos){
		int ret=0;
		while(pos){
			ret+=t[pos];
			pos-=lowbit(pos);
		}
		return ret;
	}
	inline int rquery(int pos){
		return sum-query(pos-1);
	}
}t1;

int n;
struct Query{
	int l,r,k;
};
Query q[MAXN];

int ans[MAXN];
int prk[MAXN],qrk[MAXN];

bool cmpr(int a,int b){
	return q[a].r<q[b].r;
}
bool cmplk(int a,int b){
	return q[a].l+q[a].k<q[b].l+q[b].k;
}
bool cmpl(int a,int b){
	return q[a].l>q[b].l;
}
bool cmprk(int a,int b){
	return q[a].r-q[a].k>q[b].r-q[b].k;
}

int main(){
	ios::sync_with_stdio(false);
	
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>q[i].l>>q[i].r>>q[i].k;
	}
	for(int i=1;i<=n;i++){
		prk[i]=qrk[i]=i;
	}
	
	sort(prk+1,prk+n+1,cmpr);
	sort(qrk+1,qrk+n+1,cmplk);
	int p=1;
	for(int i=1;i<=n;i++){
		while(p<=n){
			if(q[prk[p]].r>=q[qrk[i]].l+q[qrk[i]].k){
				break;
			}
			t1.add(q[prk[p]].r-q[prk[p]].l,1);
			p++;
		}
		ans[qrk[i]]-=t1.rquery(q[qrk[i]].k);
	}
	while(p<=n){
		t1.add(q[prk[p]].r-q[prk[p]].l,1);
		p++;
	}
	for(int i=1;i<=n;i++){
		ans[i]+=t1.rquery(q[i].k);
	}
	
	sort(prk+1,prk+n+1,cmpl);
	sort(qrk+1,qrk+n+1,cmprk);
	p=1;
	t1.clear();
	for(int i=1;i<=n;i++){
		while(p<=n){
			if(q[prk[p]].l<=q[qrk[i]].r-q[qrk[i]].k){
				break;
			}
			t1.add(q[prk[p]].r-q[prk[p]].l,1);
			p++;
		}
		ans[qrk[i]]-=t1.rquery(q[qrk[i]].k);
	}	
	
	for(int i=1;i<=n;i++){
		cout<<ans[i]-1<<endl;	
	}
	
	return 0;
}
```

对于动态开点线段树，可以参考 @[oyzr](https://www.luogu.com.cn/user/573215) 和 @[oyzr2238](https://www.luogu.com.cn/user/112155) 两位同学（注意，确实是两位同学）的代码，他们的提交记录如下：

+ <https://www.luogu.com.cn/record/152857551>
+ <https://www.luogu.com.cn/record/152857974>
