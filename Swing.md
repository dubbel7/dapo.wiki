extends JFrame

    private void initUI() {

        setTitle("Murex Test Harness");

        setPreferredSize(new Dimension(1000, 700));
        setMinimumSize(new Dimension(1000, 700));

        setLocationRelativeTo(null);
        setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);

        JTabbedPane tabbedPane = new JTabbedPane();
        tabbedPane.addTab("Tab name", new XXXPanel());

        add(tabbedPane);
        tabbedPane.setTabLayoutPolicy(JTabbedPane.SCROLL_TAB_LAYOUT);

        pack();
    }

run app

        EventQueue.invokeLater(new Runnable() {

            @Override
            public void run() {
                XXXHarness ex = new XXXTestHarness();
                ex.setVisible(true);
            }
        });