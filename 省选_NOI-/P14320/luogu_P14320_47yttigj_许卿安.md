下文中，若无特殊说明，“二分”的步骤如下：
- 查询 $1$ 至 $mid$ 内是否存在损坏灯泡（点亮的灯泡数是否等于 $0$（正常的灯泡均没有被点亮）或区间长度（正常的灯泡均被点亮））。
- 若有，则 $r\leftarrow mid$；否则 $l\leftarrow mid+1$。
- 若某个时刻 $l=r$，则 $l$ 处的灯泡损坏。

### ez ver.（只有一个损坏的灯泡）

首先显然要将所有灯反转一次。然后查询所有灯中有多少被点亮：
- 若只有 $n-1$ 盏灯被点亮，则说明损坏的灯泡没有取反。此时直接二分查找即可。
- 若 $n$ 盏灯全部被点亮，则说明损坏的灯泡取反了。由于损坏的灯泡不会连续两次取反，我们再将所有灯反转，然后二分查找即可。

最多操作次数为 $2+1+\left\lceil\log_2n\right\rceil$，最大为 $13$，可以通过。

:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

int n;

void rev(int l,int r){cout<<"1 "<<l<<" "<<r<<"\n";}
int getb(int l,int r){
    cout<<"2 "<<l<<" "<<r<<"\n";
    int x;cin>>x;return x;
}
void gs(int x){cout<<"3 "<<x<<"\n";}

int find(int x){
    int l=1,r=n;
    while(l<r){
        int mid=(l+r)/2;
        int t=getb(1,mid);
        if(t==mid*x)l=mid+1;
        else r=mid;
    }
    return l;
}

int main(){
  	int t;cin>>t;
    while(t--){
        cin>>n;
        rev(1,n);int t=getb(1,n),f=1;
        if(t==n) rev(1,n),f=0;
        gs(find(f));
    }
	return 0;
}
```
:::

### hd ver.（有两个损坏的灯泡）

首先显然要将所有灯反转一次。然后查询所有灯中有多少被点亮：
- 若只有 $n-2$ 盏灯被点亮，则说明损坏的灯泡均没有取反。此时先二分查找靠左的损坏灯泡，然后在该灯泡右边二分查找靠右的损坏灯泡。
- 若 $n$ 盏灯全部被点亮，则说明损坏的灯泡均取反了。由于损坏的灯泡不会连续两次取反，我们再将所有灯反转，然后先二分查找靠左的损坏灯泡，然后在该灯泡右边二分查找靠右的损坏灯泡即可。
- 若有 $n-1$ 盏灯被点亮，则说明损坏的灯泡仅有一盏取反。此时先二分查找该损坏灯泡，然后再次将所有灯泡取反。此时未知的损坏灯泡被点亮，已知的损坏灯泡的点亮状态未知。
  - 95pts：先查询已知的损坏灯泡左边有没有灯被点亮（如果已知的损坏灯泡是第 $1$ 个或第 $n$ 个则无需查询），若有则在该灯泡左侧二分查找，否则在该灯泡右侧二分查找。最多时操作次数为 $2+\left\lceil\log_2n\right\rceil+1+1+\left\lceil\log_2n\right\rceil$，最大为 $22$。
  - 100pts：直接二分，但是**二分方式略有不同**：每次若已知的损坏灯泡在 $mid$ 左边则询问 $mid$ 右边是否有被点亮的灯泡，否则询问 $mid$ 左边是否有被点亮的灯泡。最多时操作次数为 $2+\left\lceil\log_2n\right\rceil+1+\left\lceil\log_2n\right\rceil$，最大为 $21$。

:::info[95pts 代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

int n;

void rev(int l,int r){cout<<"1 "<<l<<" "<<r<<"\n";}
int getb(int l,int r){
    cout<<"2 "<<l<<" "<<r<<"\n";
    int x;cin>>x;return x;
}
void gs(int x,int y){cout<<"3 "<<x<<" "<<y<<"\n";}

int find(int l,int r,int x){
    while(l<r){
        int mid=(l+r)/2;
        int t=getb(l,mid);
        if(t==(mid-l+1)*x) l=mid+1;
        else r=mid;
    }
    return l;
}

int main(){
  	int t;cin>>t;
    while(t--){
        cin>>n;
        rev(1,n);int t=getb(1,n),f=1;
        if(t==n-2){
            int b1=find(1,n,1);
            int b2=find(b1+1,n,1);
            gs(b1,b2);
        }
        else if(t==n-1){
            int b1=find(1,n,1),b2;
            rev(1,n);
            if(b1==1) b2=find(2,n,0);
            else if(b1==n) b2=find(1,n-1,0);
            else{
                t=getb(1,b1-1);
                if(t==1) b2=find(1,b1-1,0);
                else b2=find(b1+1,n,0);
            }
            gs(b1,b2);
        }
        else{
            rev(1,n);
            int b1=find(1,n,0);
            int b2=find(b1+1,n,0);
            gs(b1,b2);
        }
    }
	return 0;
}
```
:::

:::info[100pts 代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

int n;

void rev(int l,int r){cout<<"1 "<<l<<" "<<r<<"\n";}
int getb(int l,int r){
    cout<<"2 "<<l<<" "<<r<<"\n";
    int x;cin>>x;return x;
}
void gs(int x,int y){cout<<"3 "<<x<<" "<<y<<"\n";}

int find(int l,int r,int x){
    while(l<r){
        int mid=(l+r)/2;
        int t=getb(l,mid);
        if(t==(mid-l+1)*x) l=mid+1;
        else r=mid;
    }
    return l;
}

int main(){
  	int t;cin>>t;
    while(t--){
        cin>>n;
        rev(1,n);int t=getb(1,n),f=1;
        if(t==n-2){
            int b1=find(1,n,1);
            int b2=find(b1+1,n,1);
            gs(b1,b2);
        }
        else if(t==n-1){
            int b1=find(1,n,1),b2;
            rev(1,n);
            int l=1,r=n;
            while(l<r){
                int mid=(l+r)/2;
                if(b1<=mid){
                    t=getb(mid+1,r);
                    if(t==0) r=mid;
                    else l=mid+1;
                }
                else{
                    t=getb(l,mid);
                    if(t==0) l=mid+1;
                    else r=mid;
                }
            }
            gs(b1,l);
        }
        else{
            rev(1,n);
            int b1=find(1,n,0);
            int b2=find(b1+1,n,0);
            gs(b1,b2);
        }
    }
	return 0;
}
```
:::
