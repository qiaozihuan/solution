## 前言

这是一道**倍增**加**并查集**的经典题，思路与 [P3295 [SCOI2016] 萌萌哒](https://www.luogu.com.cn/problem/P3295) 基本一致。

## 题目大意

给定一个长度为 $n$ 的整数序列 $a$，构造一个整数序列 $s$，对于所有的整数 $i(1\le i\le n)$ 和 $j(1\le j \le a_i)$，满足 $1\le s_i\le n$ 且 $s_j = s_{j-a_i+1}$，使序列 $s$ 中不同元素数量**最多**，输出满足要求的**字典序最小**的序列 $s$。

## 思路

不难想到可以用**并查集**把必须相同的元素的位置合并起来，然后输出。对于每个元素需要枚举区间 $[1,a_i]$，一共有 $n$ 个元素，时间复杂度为 $O(n^2)$，而本题中的 $n\le2\times10^5$，无法通过全部测试点。

那么该怎么办呢？可以使用**倍增优化**。将区间的长度进行**二进制拆分**，例如当区间长度为 $7$ 时，可以将区间拆分为长度为 $4$ 和 $2$ 和 $1$ 的小区间并分别进行并查集的合并操作。这样可以将每个元素的时间复杂度降至 $O(\log n)$。

接着，再在循环外将每个区间对半分开后分别对应合并，效果就和每个元素逐个合并是一样的，但是时间复杂度有所降低。

最后，统计答案。若该元素的祖先为他本身，那么使用一个 $cnt$ 从 $0$ 开始计数并输出；否则输出该元素祖先的值。

该程序时间复杂度为 $O(n \log n)$。

## 代码

```cpp
#include<iostream>
using namespace std;
const int N=2e5+5;
int n,a[N],fa[N][20],ans[N],cnt;
//并查集操作 
void init(){
    for(int i=1;i<=n;i++) for(int j=0;j<=18;j++) fa[i][j]=i;
}
int find(int x,int k){
    return fa[x][k]==x?x:fa[x][k]=find(fa[x][k],k);//路径压缩 
}
void merge(int a,int b,int k){
    int x=find(a,k),y=find(b,k);
    if(x<y) swap(x,y);//按字典序合并 
    if(x!=y) fa[x][k]=y;
}
int main(){
    scanf("%d",&n);
    init();//初始化 
    for(int i=1;i<=n;i++){
        scanf("%d",&a[i]);
        //二进制拆分区间后合并 
        int k=1;
        for(int j=18;j>=0;j--){
            if(k>a[i]) break;
            if(k+(1<<j)-1>a[i]) continue;
            merge(k,k+i-a[i],j);
            k+=1<<j;//每次往后跳 1<<j 个 
        }
    }
    //将区间逐步拆解并合并直至成为单个元素 
    for(int j=18;j;j--){
        for(int i=1;i<=n && i+(1<<(j-1))<=n;i++){//这里的循环条件注意不要漏写！ 
        	int x=find(i,j);
        	//分别往后跳 1<<j 个 
            merge(x,i,j-1);
			merge(x+(1<<(j-1)),i+(1<<(j-1)),j-1); 
        }
    }
    //输出 
    for(int i=1;i<=n;i++){
    	int t=find(i,0);
    	if(t==i) ans[i]=++cnt;
    	else ans[i]=ans[t];
    	printf("%d ",ans[i]);
	}
    return 0;
}

```
