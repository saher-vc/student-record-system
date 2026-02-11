# student-record-system
its a university student record system with double linked list. this system help to keep the record the student can be added , removed ,search by roll number , top student have a list and it display result in backward and forward traverse order
#include <iostream>
#include <string>
using namespace std;
class node
{
public:
    int roll_no;
    string name;
    string department;
    float CGPA;
    int semster;
    node *next;
    node *prev;
    node(int r, string n, string d, float g, int s)
    {
        roll_no = r;
        name = n;
        department = d;
        CGPA = g;
        semster = s;
        prev = next =NULL;
    }
};
class DLL
{
private:
    node *head;
    node *tail;

public:
    int currsize;
    DLL()
    {
        head = tail =NULL;
        currsize = 0;
    }
    int countsize()
    {
        return currsize;
    }
    void insertAtStart(node *newbox)
    {
        // node*newbox=new node();
        newbox->prev = NULL;
        newbox->next = head;
        if (newbox->prev == NULL)
        {
            head->prev = newbox;
        }
        else
        {
            tail = newbox;
        }
        head = newbox;
        cout << "inserted at start" << "name" << newbox->name << "roll number" << newbox->roll_no << endl;
        currsize++;
    }
    void insertAtEnd(node *newbox)
    {
        // node*newbox=new node();
        if (tail != NULL)
        {
            tail->next = newbox;
        }
        else
        {
            head = newbox;
        }
        tail = newbox;
        currsize++;
        cout << "student addded at end is" << "name" << newbox->name << "roll number" << newbox->roll_no << endl;
    }
    void insertBysearch(node *newbox)
    {
        int pos;
        cout << "enter after which roll number you want to inset" << endl;
        cin >> pos;
        // node*newbox=new node();
        node *temp;
        temp = head;
        for (int i = 0; i < pos - 1 && temp != NULL; i++)
        {
            temp = temp->next;
        }
        if (temp == NULL)
        {
            cout << "invalid out off range" << endl;
            delete newbox;
            return;
        }
//        if (pos == 1)
//        {
//            insertAtStart;
//        }
        // if(pos==tail)
        //{
        //  insertAtEnd;
        //}
        else

            newbox->next = temp->next;
        newbox->prev = temp;
        if (temp->next != NULL)
        {
            temp->next->prev = newbox;
        }
        else
        {
            tail = newbox;
        }
        temp->next = newbox;
        currsize++;
        cout << "Inserted at position" << pos << ":" << newbox->name << endl;
    }
    // deleting portion
    void removeAtstart()
    {
        if (head == NULL)
        {
            cout << "list is empty" << endl;
            return;
        }
        node *temp = head;
        head = head->next;
        if (head != NULL)
        {
            head->prev = NULL;
        }
        else
        {
            tail = NULL;
        }
        delete temp;
        currsize--;
        cout << "the deleted student name is" << temp->name << "roll number" << temp->roll_no << endl;
    }
    void removeFromlast()
    {
        node *temp;
        while (temp != NULL)
        {
            temp = temp->next;
        }
        tail->prev = tail;
        tail->next = NULL;
        delete temp;
        currsize--;
        cout << "the deleted student name is" << temp->name << "roll number" << temp->roll_no << endl;
    }
    void removeByRollNo()
    {
        int target;
        cout << "enter targeted roll number" << endl;
        cin >> target;
        node *temp;
        for (int i = 0; i == target && temp != NULL; i++)
        {
            temp = temp->next;
        }
        temp->prev = temp->next;
        temp->next->prev = temp->prev;
        delete temp;
        currsize--;
        cout << "the deleted student name is" << temp->name << "roll number" << temp->roll_no << endl;
    }

    // updating CGPA
    void updatingCGPa()
    {
        int tarroll;
        cout << "enter roll number of student whose CGPA you want to update" << endl;
        cin >> tarroll;
        float GPA;
        node *temp = head;
        while (temp != NULL)
        {
            if (temp->roll_no == tarroll)
            {
                cout << "enter new CGPA" << endl;
                cin >> GPA;
                temp->CGPA = GPA;
            }
            temp = temp->next;
        }
        cout << "the updated CGPA is" << GPA << "the student name is" << temp->name << endl;
    }
    // displayinggg data
    void forwardtarverse()
    {
        if (head == NULL)
        {
            cout << "list is empty" << endl;
            return;
        }
        node *temp = head;
        cout << "forward tarverse" << endl;
        while (temp->next != NULL)
        {
            cout << "student name" << " " << temp->name << endl;
            cout << "roll number" << " " << temp->roll_no << endl;
            cout << "departement" << " " << temp->department << endl;
            cout << "CGPA" << " " << temp->CGPA << endl;
            cout << "semester" << " " << temp->semster << endl;
            temp = temp->next;
        }
        cout << endl;
    }
    void backwardtravers()
    {
        if (tail == NULL)
        {
            cout << "list is empty" << endl;
            return;
        }
        node *temp = tail;
        cout << "baclward traverse" << endl;
        while (temp->next != NULL)
        {
            cout << "student name" << " " << temp->name << endl;
            cout << "roll number" << " " << temp->roll_no << endl;
            cout << "departement" << " " << temp->department << endl;
            cout << "CGPA" << " " << temp->CGPA << endl;
            cout << "semester" << " " << temp->semster << endl;
            temp = temp->next;
        }
        cout << endl;
    }
    void highgpa()
    {
        node *temp = head;
        while (temp != NULL)
        {
            if (temp->CGPA > 3.5)
            {
                cout << "student name" << " " << temp->name << endl;
                cout << "roll number" << " " << temp->roll_no << endl;
                cout << "departement" << " " << temp->department << endl;
                cout << "CGPA" << " " << temp->CGPA << endl;
                cout << "semester" << " " << temp->semster << endl;
                temp = temp->next;
            }
            cout << endl;
        }
    }
    void searchByRoll()
    {
        int rono;
        cout << "enter roll number of student you want the information of" << endl;
        cin >> rono;
        node *temp = head;
        while (temp->next != NULL)
        {
            if (temp->roll_no == rono)
            {
                cout << "student name" << " " << temp->name << endl;
                cout << "roll number" << " " << temp->roll_no << endl;
                cout << "departement" << " " << temp->department << endl;
                cout << "CGPA" << " " << temp->CGPA << endl;
                cout << "semester" << " " << temp->semster << endl;
                temp = temp->next;
            }
            cout << endl;
        }
    }
};
int main()
{
    DLL st;
    int r,s;
    float g;
    string n, d;
    int choice;
    cout << "enter student name" << endl;
    cin >> n;
    cout << "enter student roll number" << endl;
    cin >> r;
    cout << "enter department" << endl;
    cin >> d;
    cout << "enter semester" << endl;
    cin >> s;
    cout << "enter CGPA" << endl;
    cin >> g;
    node *newbox = new node(r, n, d, g,s);
    cout << "1.enter student data at start" << endl;
    cout << "2.enter data at end \n 3.enter data by roll number" << endl;
    cout << "4.updatye the cgpa \n5.search student by roll number" << endl;
    cout << "6.delete student by roll number\n 7.delete student data from start" << endl;
    cout << "8.delete data from last \n 9.search student with highest cgpa" << endl;
    cout << "10.forward dispaly \n 11.backward display" << endl;
    cout << "enter your choice" << endl;
    cin >> choice;
    if (choice == 1)
    {
        st.insertAtStart(newbox);
        st.countsize();
    }
    else if (choice == 2)
    {
        st.insertAtEnd(newbox);
        st.countsize();
    }
    else if (choice == 3)
    {
        st.insertBysearch(newbox);
        st.countsize();
    }
    else if (choice == 4)
    {
        st.updatingCGPa();
    }
    else if (choice == 5)
    {
        st.searchByRoll();
    }
    else if (choice == 6)
    {
        st.removeByRollNo();
        st.countsize();
    }
    else if (choice == 7)
    {
        st.removeAtstart();
        st.countsize();
    }
    else if (choice == 8)
    {
        st.removeFromlast();
        st.countsize();
    }
    else if (choice == 9)
    {
        st.highgpa();
    }
    else if (choice == 10)
    {
        st.forwardtarverse();
        st.countsize();
    }
    else if (choice == 11)
    {
        st.backwardtravers();
        st.countsize();
    }
    else
    {
        cout << "wrong input" << endl;
    }
}