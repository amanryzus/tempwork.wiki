#include<iostream>
#include <list>
using namespace std;
list<int> a[100],q;
//list<int>::iterator it;
int n,v,u,i,visit[100],s;
void read_graph()
{
 cout<<"Enter total no. vertex \n";
 cin>>n;
 cout<<"Enter edge(u,v) "<<endl;
 for(i=0;i<n*n;i++)
 {
 cin>>u>>v;
 if(v==-1 or u==-1 or u>n or v>n)
 break;
 a[u].push_front(v);
 a[v].push_front(u);
 }
}
void BFS()
{
 int vert,temp;
 cout<<"Enter Source within "<<n<<" \n";
 cin>>s;
 cout<<s<<"\t";
 visit[s]=1;
 q.push_front(s);
 while(!q.empty())
 {
 vert=q.back();
 q.pop_back(); // storing the popped value of the q in vert
 for(temp=a[vert].back();temp;temp=a[vert].back())
 {
 a[vert].pop_back();
 if(!visit[temp])
 {
 cout<<temp<<"\t";
 q.push_front(temp);
 visit[temp]=1;
 }
 if(a[vert].empty())
 break;
 }
 }
}
int main()
{
 read_graph();
 BFS();
}






#include<iostream>
#include <list>
using namespace std;
list<int> a[100];
list<int>::iterator it;
int n,v,u,i,visit[100];
void read_graph()
{
 cout<<"Enter total no. vertex \n";
 cin>>n;
 cout<<"Enter edge(u,v) "<<endl;
 for(i=0;i<n*n ;i++)
 {
 cin>>u>>v;
 if(v==-1 or u==-1 or u>n or v>n)
 break;
 a[u].push_back(v);
 a[v].push_back(u);
 }
}
void DFS(int s)
{
 int temp;
 cout<<s<<"\t";
 visit[s]=1;
 for(temp=a[s].back();temp;temp=a[s].back())
 {
 a[s].pop_back();
 if(!visit[temp])
 {
 DFS(temp);
 }
 if(a[s].empty())
 break;
 }
 }
int main()
{
 int s;
 read_graph();
 cout<<"Enter Source within "<<n<<" \n";
 cin>>s;
 DFS(s);
}





/*
Experiment No. 1 : Given a set of men and women produce a stable
 matching between them.
Assumptions: Men propose first.
// Input: men's preference list: men[][]
Women's prefrence list women[][]
mMark[]: To keep track of the men who are all free.
wc[]: Women partnered with men: To pair the woman 'w' with man 'm'
mc[]: Final matching set
*/

#include<iostream>
#include<cstdio>
#include<math.h>
#define MAX 500
using namespace std;

int men[MAX][MAX],women[MAX][MAX],mMark[MAX],mc[MAX],wc[MAX];

int wPrefersMOverM1(int w,int m,int m1,int n){
    int i;
    for(i=1;i<=n;i++){
        if(women[w][i]==m)         //Check in the woman 'w' preference list women[][];
            return 1;               // If it is 'm' return true else if it is 'm1' return false.
        else if(women[w][i]==m1)
            return 0;               //return false
    }
}
void stableMarriage(int n){
    int i,freecount=n;    // Initalize freecount to the number of men
    //freecount---> To keep track of free men
    for(i=1;i<=MAX;i++){
        mMark[i]=0;   //Initially mark all the men as free mMark[]=0;
        wc[i]=-1;     //and women partner i.e. wc[]=-1
    }
    while(freecount>0){
        int m;
        for(m=1;m<=n;m++){
            //Get the free man m from mMark[]=0;
            for(i=1;i<=n && mMark[m]==0;i++){
                int w=men[m][i];  // Get the first woman whom man 'm' prefers from men[m][] and repeat for the next                                     iteration
                if(wc[w]==-1){    // Check if womam 'w' is free from the wc[]
                    wc[w]=m;// If 'yes', then mark woman 'w' in wc[w]='m'
                    mMark[m]=1;//and mark man 'm' in mMark[m]=1;
                    freecount--;// and decrement the freecount;
                }
                else{
                    int m1=wc[w];            // There is some man 'm1' in wc[w]. Get him.
                    if(wPrefersMOverM1(w,m,m1,n)){    // Check the preference of woman 'w' now if she prefers 'm' over 'm1'.
                        wc[w]=m;// If 'yes', then mark woman 'w' in wc[w]='m'
                        mMark[m]=1;//and mark man 'm' in mMark[m]=1;
                        mMark[m1]=0;// and mark man 'm1' in mMark[m1]=0;;
                    }
                }
            }
        }
    }
}
int main(){
    int n,i,j;
    cout<<"enter the no. of men and women"<<endl;
    cin>>n;
    cout<<"enter the women's preference list"<<endl;
    for(i=1;i<=n;i++){
        cout<<"enter the preference for the "<<i<<"  woman :   ";
        for(j=1;j<=n;j++){
            cin>>women[i][j];
        }
    }
    cout<<"women's preference list: "<<endl;
    for(i=1;i<=n;i++){
        for(j=1;j<=n;j++){
            cout<<women[i][j]<<"  ";
        }
        cout<<endl;
    }
    cout<<"enter the men's preference list "<<endl;
    for(i=1;i<=n;i++){
        cout<<"enter the preference for the "<<i<<" man :   ";
        for(j=1;j<=n;j++){
            cin>>men[i][j];
        }
    }
    cout<<"men's preference list: "<<endl;
    for(i=1;i<=n;i++){
         for(j=1;j<=n;j++){
            cout<<men[i][j]<<"  ";
        }
        cout<<endl;
    }
    stableMarriage(n);

    for(i=1;i<=n;i++)	//Put the partner of each woman in wc[] to mc[] for each man
	{
		mc[wc[i]]=i;
	}

	for(i=1;i<=n;i++)	// Print each man and his woman partner
		cout<<i<< " man is paired with "<<mc[i]<<" woman"<<endl;
    return 0;
}
