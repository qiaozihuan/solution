平衡树。

发现前 3 个操作能通过模板的拼凑弄出来，注意删除的时候打个标记，不然就会在删除的树里找半天。

第 5 个操作也是板子的。

第 6 个操作状压一下，记录子树内的状态，0 表示没有，1 表示有。然后直接使用系统函数统计答案即可。

难点在于操作 4。先下传标记。注意得从上到下下传，不然有残留。注意在过程中维护父亲节点，然后计算中序遍历，若被标记，特判。

代码：


```cpp
/*采用 FHQ_treap*/
#include<bits/stdc++.h>
using namespace std;
mt19937 rd(time(NULL));
const int N=2e5+10;
int n,m,i,root,id[N],c,x,y,fa[N];
char a[N],op[2],ch;
struct FHQ{
	int l,r,size,rk,val,st,tag,fa;
}tr[N];
int add_node(int val)
{
	c++;
	tr[c].val=val;
	tr[c].rk=rd();
	tr[c].size=1;
	tr[c].st=(1<<val);
	return c;
}
void pushdown(int k)
{
	if (!tr[k].tag) return;
	tr[tr[k].l].tag^=1;
	tr[tr[k].r].tag^=1;
	swap(tr[k].l,tr[k].r);
	tr[k].tag=0;
}
void update(int k)
{
	tr[k].size=tr[tr[k].l].size+tr[tr[k].r].size+1;
	tr[k].st=(tr[tr[k].l].st|tr[tr[k].r].st|(1<<tr[k].val));
}
void split(int k,int &a,int &b,int x,int fx,int fy)
{
	if (k==0)
	{
		a=b=0;
		return;
	}
	pushdown(k);
	if (tr[tr[k].l].size+1<=x)
	{
		a=k;
		tr[k].fa=fx;
		split(tr[k].r,tr[k].r,b,x-tr[tr[k].l].size-1,k,fy);
	}
	else
	{
		b=k;
		tr[k].fa=fy;
		split(tr[k].l,a,tr[k].l,x,fx,k);
	}
	update(k);
}
void merge(int &k,int a,int b)
{
	if (a==0||b==0)
	{
		k=a+b;
		return;
	}
	if (tr[a].rk<=tr[b].rk)
	{
		k=a;
		pushdown(a);
		tr[b].fa=a;
		merge(tr[a].r,tr[a].r,b);
	}
	else
	{
		k=b;
		pushdown(b);
		tr[a].fa=b;
		merge(tr[b].l,a,tr[b].l);
	}
	update(k);
}
void insert(int &k,int x,int val)
{
	int a=0,b=0,cur=add_node(val);
	split(k,a,b,x,0,0);
	merge(a,a,cur);
	merge(k,a,b);
}
void del(int &k,int x)
{
	int a=0,b=0,z=0;
	split(k,a,b,x,0,0);
	split(a,a,z,x-1,0,0);
	tr[z].val=-1;
	merge(z,tr[z].l,tr[z].r);
	merge(a,a,z);
	merge(k,a,b);
}
void reverse(int &k,int l,int r)
{
	int a=0,b=0,z=0;
	split(k,a,b,r,0,0);
	split(a,a,z,l-1,0,0);
	tr[z].tag^=1;
	merge(a,a,z);
	merge(k,a,b);
}
int query(int &k,int l,int r)
{
	int a=0,b=0,z=0;
	split(k,a,b,r,0,0);
	split(a,a,z,l-1,0,0);
	int t=__builtin_popcount(tr[z].st);
	merge(a,a,z);
	merge(k,a,b);
	return t;
}
char print(int &k,int x)
{
	int a=0,b=0,z=0;
	split(k,a,b,x,0,0);
	split(a,a,z,x-1,0,0);
	char c=tr[z].val+'a';
	merge(a,a,z);
	merge(k,a,b);
	return c;
}
void dfs(int x)
{
	if (tr[x].fa) dfs(tr[x].fa);
	pushdown(x);
}
int fd(int x)
{
	if (tr[x].val==-1) return 0;
	dfs(x);
	int res=tr[tr[x].l].size+1;
	while (tr[x].fa)
	{
		if (tr[tr[x].fa].r==x) res+=tr[tr[tr[x].fa].l].size+1;
		x=tr[x].fa;
	}
	return res;
}
int main()
{
	scanf("%d%d%s",&n,&m,a+1);
	for (i=1;i<=n;i++)
	{
		id[i]=add_node(a[i]-'a');
		merge(root,root,id[i]);
	}
	while (m--)
	{
		scanf("%s%d",op,&x);
		if (op[0]=='I')
		{
			scanf("%s",&ch);
			insert(root,x,ch-'a');
		}
		else if (op[0]=='D') del(root,x);
		else if (op[0]=='R')
		{
			scanf("%d",&y);
			reverse(root,x,y);
		}
		else if (op[0]=='P') printf("%d\n",fd(x));
		else if (op[0]=='T') printf("%c\n",print(root,x));
		else if (op[0]=='Q') 
		{
			scanf("%d",&y);
			printf("%d\n",query(root,x,y));
		}
	}
	return 0;
}
```
