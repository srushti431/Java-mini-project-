
import javax.swing.*;
import javax.swing.table.*;
import java.awt.*;
import java.io.*;
import java.util.*;

class Student {

    String name;
    int rollNo;
    int[] marks;
    int total;
    double percentage;
    double cgpa;
    String grade;

    Student(String name, int rollNo, int[] marks) {

        this.name = name;
        this.rollNo = rollNo;
        this.marks = marks;

        total = 0;

        for (int m : marks) {
            total += m;
        }

        percentage = total / 5.0;
        cgpa = Math.min(10.0, percentage / 9.5);

        if (percentage >= 90)
            grade = "A+";
        else if (percentage >= 80)
            grade = "A";
        else if (percentage >= 70)
            grade = "B";
        else if (percentage >= 60)
            grade = "C";
        else if (percentage >= 50)
            grade = "D";
        else if (percentage >= 40)
            grade = "E";
        else
            grade = "F";
    }
}

public class StudentResultProcessing extends JFrame {

    JTextField nameField, rollField;
    JTextField[] markFields;

    ArrayList<Student> students = new ArrayList<>();

    DefaultTableModel model;
    JTable table;

    String[] subjects = {
        "Java", "Python", "DBMS", "OS", "CN"
    };

    Color darkBlue = new Color(35, 65, 130);
    Color lightBlue = new Color(225, 235, 255);
    Color background = new Color(240, 245, 255);
    Color buttonBlue = new Color(40, 120, 220);
    Color green = new Color(35, 160, 100);
    Color orange = new Color(230, 150, 40);

    StudentResultProcessing() {

        setTitle("Student Result Processing System");
        setSize(1100, 750);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setResizable(true);

        getContentPane().setBackground(background);

        JPanel mainPanel = new JPanel(new BorderLayout(10, 10));
        mainPanel.setBackground(background);

        mainPanel.setBorder(
            BorderFactory.createEmptyBorder(15, 15, 15, 15)
        );

        JLabel heading = new JLabel(
            "STUDENT RESULT PROCESSING SYSTEM",
            JLabel.CENTER
        );

        heading.setFont(new Font("Arial", Font.BOLD, 25));
        heading.setForeground(Color.WHITE);
        heading.setOpaque(true);
        heading.setBackground(darkBlue);

        heading.setBorder(
            BorderFactory.createEmptyBorder(20, 10, 20, 10)
        );

        JPanel inputPanel = new JPanel(
            new GridLayout(0, 4, 10, 12)
        );

        inputPanel.setBackground(lightBlue);

        inputPanel.setBorder(
            BorderFactory.createTitledBorder(
                BorderFactory.createLineBorder(darkBlue, 2),
                "Enter Student Details",
                0, 0,
                new Font("Arial", Font.BOLD, 16),
                darkBlue
            )
        );

        inputPanel.add(new JLabel("Student Name:"));

        nameField = new JTextField();
        inputPanel.add(nameField);

        inputPanel.add(new JLabel("Roll Number:"));

        rollField = new JTextField();
        inputPanel.add(rollField);

        markFields = new JTextField[5];

        for (int i = 0; i < 5; i++) {

            JLabel label = new JLabel(subjects[i] + " Marks:");
            inputPanel.add(label);

            markFields[i] = new JTextField();
            inputPanel.add(markFields[i]);
        }

        JButton addButton = new JButton("Add Student");
        JButton clearButton = new JButton("Clear Fields");
        JButton saveButton = new JButton("Save Report");

        addButton.setBackground(buttonBlue);
        addButton.setForeground(Color.WHITE);

        clearButton.setBackground(orange);
        clearButton.setForeground(Color.WHITE);

        saveButton.setBackground(green);
        saveButton.setForeground(Color.WHITE);

        addButton.setFocusPainted(false);
        clearButton.setFocusPainted(false);
        saveButton.setFocusPainted(false);

        inputPanel.add(addButton);
        inputPanel.add(clearButton);
        inputPanel.add(saveButton);
        inputPanel.add(new JLabel(""));

        nameField.setFont(new Font("Arial", Font.PLAIN, 14));
        rollField.setFont(new Font("Arial", Font.PLAIN, 14));

        for (JTextField field : markFields) {
            field.setFont(new Font("Arial", Font.PLAIN, 14));
            field.setBackground(Color.WHITE);
        }

        nameField.setBackground(Color.WHITE);
        rollField.setBackground(Color.WHITE);

        JPanel topPanel = new JPanel(new BorderLayout(10, 10));
        topPanel.setBackground(background);

        topPanel.add(heading, BorderLayout.NORTH);
        topPanel.add(inputPanel, BorderLayout.CENTER);

        mainPanel.add(topPanel, BorderLayout.NORTH);

        String[] columns = {
            "Rank", "Roll No", "Name",
            "Total", "Percentage", "Grade", "CGPA"
        };

        model = new DefaultTableModel(columns, 0) {

            @Override
            public boolean isCellEditable(int row, int col) {
                return false;
            }
        };

        table = new JTable(model);

        table.setRowHeight(30);
        table.setFont(new Font("Arial", Font.PLAIN, 14));
        table.setGridColor(new Color(200, 210, 230));
        table.setSelectionBackground(new Color(180, 210, 255));
        table.setSelectionForeground(Color.BLACK);

        JTableHeader header = table.getTableHeader();

        header.setBackground(darkBlue);
        header.setForeground(Color.WHITE);
        header.setFont(new Font("Arial", Font.BOLD, 14));
        header.setPreferredSize(new Dimension(100, 35));

        DefaultTableCellRenderer renderer =
            new DefaultTableCellRenderer() {

            @Override
            public Component getTableCellRendererComponent(
                JTable table, Object value,
                boolean selected, boolean focus,
                int row, int column
            ) {

                Component c =
                    super.getTableCellRendererComponent(
                        table, value, selected, focus,
                        row, column
                    );

                if (!selected) {

                    if (row % 2 == 0) {
                        c.setBackground(lightBlue);
                    } else {
                        c.setBackground(Color.WHITE);
                    }
                }

                setHorizontalAlignment(JLabel.CENTER);
                return c;
            }
        };

        for (int i = 0; i < table.getColumnCount(); i++) {

            table.getColumnModel().getColumn(i)
                .setCellRenderer(renderer);
        }

        JScrollPane scrollPane = new JScrollPane(table);
        scrollPane.getViewport().setBackground(Color.WHITE);

        JPanel tablePanel = new JPanel(new BorderLayout());
        tablePanel.setBackground(background);

        tablePanel.setBorder(
            BorderFactory.createTitledBorder(
                BorderFactory.createLineBorder(darkBlue, 2),
                "Student Results",
                0, 0,
                new Font("Arial", Font.BOLD, 16),
                darkBlue
            )
        );

        tablePanel.add(scrollPane, BorderLayout.CENTER);

        mainPanel.add(tablePanel, BorderLayout.CENTER);

        addButton.addActionListener(e -> addStudent());
        clearButton.addActionListener(e -> clearFields());
        saveButton.addActionListener(e -> saveReportCards());

        add(mainPanel);
        setVisible(true);
    }

    void addStudent() {

        try {

            String name = nameField.getText().trim();

            if (name.isEmpty()) {
                throw new Exception("Enter student name!");
            }

            int rollNo = Integer.parseInt(
                rollField.getText().trim()
            );

            if (rollNo <= 0) {
                throw new Exception(
                    "Roll number must be positive!"
                );
            }

            for (Student s : students) {

                if (s.rollNo == rollNo) {
                    throw new Exception(
                        "Roll number already exists!"
                    );
                }
            }

            int[] marks = new int[5];

            for (int i = 0; i < 5; i++) {

                marks[i] = Integer.parseInt(
                    markFields[i].getText().trim()
                );

                if (marks[i] < 0 || marks[i] > 100) {
                    throw new Exception(
                        subjects[i] +
                        " marks must be between 0 and 100!"
                    );
                }
            }

            Student student =
                new Student(name, rollNo, marks);

            students.add(student);

            updateTable();

            JOptionPane.showMessageDialog(
                this,
                "Student Added Successfully!",
                "Success",
                JOptionPane.INFORMATION_MESSAGE
            );

            clearFields();

        } catch (NumberFormatException ex) {

            JOptionPane.showMessageDialog(
                this,
                "Please enter valid numeric values!",
                "Input Error",
                JOptionPane.ERROR_MESSAGE
            );

        } catch (Exception ex) {

            JOptionPane.showMessageDialog(
                this,
                ex.getMessage(),
                "Error",
                JOptionPane.ERROR_MESSAGE
            );
        }
    }

    void updateTable() {

        model.setRowCount(0);

        ArrayList<Student> sortedStudents =
            new ArrayList<>(students);

        sortedStudents.sort(
            (s1, s2) ->
                Integer.compare(s2.total, s1.total)
        );

        for (int i = 0; i < sortedStudents.size(); i++) {

            Student s = sortedStudents.get(i);

            model.addRow(new Object[] {

                i + 1,
                s.rollNo,
                s.name,
                s.total,
                String.format("%.2f%%", s.percentage),
                s.grade,
                String.format("%.2f", s.cgpa)

            });
        }
    }

    void clearFields() {

        nameField.setText("");
        rollField.setText("");

        for (JTextField field : markFields) {
            field.setText("");
        }
    }

    void saveReportCards() {

        if (students.isEmpty()) {

            JOptionPane.showMessageDialog(
                this,
                "No student records available!"
            );

            return;
        }

        try {

            ArrayList<Student> sortedStudents =
                new ArrayList<>(students);

            sortedStudents.sort(
                (s1, s2) ->
                    Integer.compare(s2.total, s1.total)
            );

            BufferedWriter bw = new BufferedWriter(
                new FileWriter("ReportCards.txt")
            );

            bw.write("STUDENT RESULT PROCESSING SYSTEM");
            bw.newLine();

            bw.write("================================");
            bw.newLine();

            for (int i = 0; i < sortedStudents.size(); i++) {

                Student s = sortedStudents.get(i);

                bw.newLine();

                bw.write("Rank: " + (i + 1));
                bw.newLine();

                bw.write("Name: " + s.name);
                bw.newLine();

                bw.write("Roll Number: " + s.rollNo);
                bw.newLine();

                for (int j = 0; j < 5; j++) {

                    bw.write(
                        subjects[j] + ": " + s.marks[j]
                    );

                    bw.newLine();
                }

                bw.write("Total Marks: " + s.total);
                bw.newLine();

                bw.write(
                    "Percentage: " +
                    String.format("%.2f%%", s.percentage)
                );

                bw.newLine();

                bw.write("Grade: " + s.grade);
                bw.newLine();

                bw.write(
                    "CGPA: " +
                    String.format("%.2f", s.cgpa)
                );

                bw.newLine();

                bw.write("--------------------------------");
                bw.newLine();
            }

            bw.close();

            JOptionPane.showMessageDialog(
                this,
                "Report Cards Saved Successfully!\n" +
                "File: ReportCards.txt",
                "Saved",
                JOptionPane.INFORMATION_MESSAGE
            );

        } catch (IOException ex) {

            JOptionPane.showMessageDialog(
                this,
                "Error saving file: " + ex.getMessage()
            );
        }
    }

    public static void main(String[] args) {

        SwingUtilities.invokeLater(() -> {
            new StudentResultProcessing();
        });
    }
}
