[题目传送门](https://www.luogu.com.cn/problem/P14761)。

[提交记录](https://www.luogu.com.cn/record/295070620)。

# 题目思路

比较有意思的一道平衡树练手题。首先注意到题目有插入操作，考虑平衡树实现。插入操作是平衡树的基本操作，此处不再赘述。

先考虑插入左括号时的贡献，这样会使得 $[1,l]$ 中与 $[l+1,r]$ 中右括号匹配的左括号变更，而 $[r+1,n]$ 中与 $[l+1,r]$ 左括号匹配的右括号也会变更。现在只需计算 $[l+1,r]$ 中与外区间发生匹配的括号数量。

但这感觉不是很好统计，反过来想，把 $[l+1,r]$ 单独拿出来，现在失配的括号就是之前与外区间发生匹配的括号。问题又转化为如何统计区间失配括号数量。不妨将右括号设为 $-1$，左括号设为 $1$，发现这时前缀和最小值就是失配右括号数量，同理后缀和最大值也就是失配左括号数量，直接运用线段树维护最大子段和思想。

答案即为 $[l+1,r]$ 中失配左右括号数量的两倍，注意数组不要开小，因为一次插入两个括号。

# AC CODE:

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=5e5+10;
struct Node{int lc,rc,priority,leftmin,rightmax,sum,val,size;}tree[maxn];
int root,tot;
int new_(int val){
    tot++;
    tree[tot].lc=tree[tot].rc=0;
    tree[tot].priority=rand();
    tree[tot].size=1;
    tree[tot].sum=tree[tot].val=val;
    tree[tot].leftmin=min(val,0);
    tree[tot].rightmax=max(val,0);
    return tot;
}
void update(int x){
	tree[x].size=tree[tree[x].lc].size+tree[tree[x].rc].size+1;
	tree[x].sum=tree[tree[x].lc].sum+tree[tree[x].rc].sum+tree[x].val;
	tree[x].leftmin=min(tree[tree[x].lc].leftmin,tree[tree[x].lc].sum+tree[x].val+tree[tree[x].rc].leftmin);
	tree[x].rightmax=max(tree[tree[x].rc].rightmax,tree[tree[x].rc].sum+tree[x].val+tree[tree[x].lc].rightmax);
}
void split_Kth(int x,int val,int &lefttree,int &righttree){
	if(x==0){lefttree=righttree=0;return;}
	if(tree[tree[x].lc].size+1<=val){
		lefttree=x;
		split_Kth(tree[x].rc,val-tree[tree[x].lc].size-1,tree[x].rc,righttree);
		update(x);
	}else{
		righttree=x;
		split_Kth(tree[x].lc,val,lefttree,tree[x].lc);
		update(x);
	}
}
int merge(int lefttree,int righttree){
	if(lefttree==0||righttree==0)return lefttree+righttree;
	if(tree[lefttree].priority>tree[righttree].priority){
		tree[lefttree].rc=merge(tree[lefttree].rc,righttree);
		update(lefttree);
		return lefttree;
	}else{
		tree[righttree].lc=merge(lefttree,tree[righttree].lc);
		update(righttree);
		return righttree;
	}
}
int main(){
	srand(time(0));
	int n;cin>>n;
    while(n--){
        int l,r;cin>>l>>r;
        if(l==r){
            cout<<"0\n";
            int lefttree,righttree;
            split_Kth(root,l,lefttree,righttree);
            root=merge(merge(merge(lefttree,new_(1)),new_(-1)),righttree);
        }else{
            int lefttree,righttree,mid;
            split_Kth(root,r,lefttree,righttree);
            split_Kth(lefttree,l,lefttree,mid);
            cout<<-2*tree[mid].leftmin+2*tree[mid].rightmax<<"\n"; 
            root=merge(merge(merge(merge(lefttree,new_(1)),mid),new_(-1)),righttree);
        }
    }
	return 0;
} 
```
