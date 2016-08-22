`--`
`-- Table structure for table `content``
`--`

`CREATE TABLE IF NOT EXISTS `content` (`
``content_id` int(11) NOT NULL,`
  ``cat_id` int(11) NOT NULL,`
  ``title` varchar(255) NOT NULL,`
  ``description` text NOT NULL,`
  ``descriptions` text NOT NULL,`
  ``status` enum('0','1') NOT NULL,`
  ``created_at` varchar(255) NOT NULL,`
  ``updated_at` varchar(255) NOT NULL,`
  ``price` double NOT NULL,`
  ``isupcoming` tinyint(1) NOT NULL`
`) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=9 ;`

`--`
`-- Dumping data for table `content``
`--`

`INSERT INTO `content` (`content_id`, `cat_id`, `title`, `description`, `descriptions`, `status`, `created_at`, `updated_at`, `price`, `isupcoming`) VALUES`
`(1, 4, 'GLOBAL MANAGED SECURITY SERVICES MARKET (2014 - 2022)', '<p>Duis at lectus vitae felis malesuada suscipit a ultricies nulla. Integer arcu felis, ultricies ut auctor in, cursus vel lacus. Sed id viverra erat. Vivamus at risus velit. Mauris suscipit est ut ipsum pharetra pharetra. Morbi sit amet finibus turpis. Pellentesque ac scelerisque leo. Vivamus porta, nulla in efficitur accumsan, risus urna ullamcorper est, a ultrices magna nibh ut augue.</p>\r\n', '1', '2016-02-12 18:52:22', '2016-02-21 16:19:16', 50, 1),`
`(3, 1, 'GLOBAL TELEMATICS MARKET (2014 - 2022)', '<p>Nulla ornare dolor et ipsum fringilla luctus. Etiam pellentesque risus sit amet nunc aliquam, ut condimentum nunc convallis. Aenean nec lorem ultricies, eleifend est non, faucibus odio. Phasellus placerat quis augue nec molestie. Cras varius lectus vulputate, molestie risus nec, posuere elit. Integer ac est sed turpis pretium dictum at id risus. Praesent vehicula venenatis eros at bibendum. Nulla facilisi. Nunc ac pharetra lorem, eget rutrum sapien. Praesent ultrices orci et nulla ornare, vitae sollicitudin enim pretium. Maecenas elementum mi quis orci sagittis condimentum. Ut quis sagittis eros. Proin luctus vestibulum rhoncus.</p>\r\n', '1', '2016-02-14 13:06:58', '2016-02-21 16:20:19', 10, 0),`
`(4, 1, 'GLOBAL LIDAR MARKET (2014 - 2022)', '<p>Sed eget aliquet felis. Maecenas aliquam volutpat volutpat. Curabitur vestibulum, orci eget fermentum imperdiet, elit lorem ultrices mi, non euismod ante nibh ultrices neque. Integer vitae mauris faucibus, faucibus tellus quis, vestibulum libero. Proin eget nisi rhoncus, facilisis nisl a, consequat nisl. Vivamus feugiat purus ac elit imperdiet, vitae mollis leo cursus. Aliquam erat volutpat. Donec ac pharetra mauris. Donec congue laoreet neque, non cursus erat feugiat in. Cras at velit tellus. Quisque non congue ex, vitae consequat massa. Nulla finibus nec diam nec ultrices. Nam viverra imperdiet malesuada. Phasellus eget egestas sapien, ut imperdiet velit. Fusce quis sapien blandit, pellentesque nisl quis, congue nunc.</p>\r\n', '1', '2016-02-14 13:24:13', '2016-02-21 16:20:46', 115, 0),`
`(6, 36, 'GLOBAL ENCRYPTION SOFTWARE MARKET (2014 - 2022)', '<p>Ut lorem diam, gravida ut cursus ac, commodo nec leo. Duis viverra tellus eget ultrices aliquet. Praesent non facilisis ante, sed tristique dolor. Etiam malesuada vel augue in rhoncus. Curabitur elementum lacinia mi, sit amet condimentum risus scelerisque eu. Proin semper venenatis tortor eu consequat. Nunc varius dictum tortor, ut lacinia ante gravida eleifend. Vestibulum ligula nisi, feugiat at felis ut, lobortis semper lectus.</p>\r\n', '1', '2016-02-16 21:25:12', '2016-02-21 16:21:00', 500, 0),`
`(8, 4, 'GLOBAL PERSONAL CARE APPLIANCES MARKET (2014 - 2022)', '<p>Ut vel est ex. Praesent posuere sapien dictum venenatis finibus. Curabitur euismod ex vitae est faucibus, a ultricies ipsum volutpat. Nulla mauris orci, tristique eu vehicula eget, ultricies vel eros. Aliquam pretium ante justo, vitae imperdiet lectus interdum sed. Curabitur purus arcu, ullamcorper id interdum egestas, dignissim ut sapien. Sed auctor elit id enim rhoncus imperdiet. Aenean eu justo vitae velit tempor volutpat. Ut in elit non nunc vehicula mattis nec eu risus. Nam tincidunt aliquet nisi, vel sagittis nibh blandit ut. Curabitur condimentum enim eu odio sodales gravida sit amet eu dui. Nulla ullamcorper euismod est, sit amet iaculis arcu congue sed. Aenean suscipit eu risus ut pharetra.</p>\r\n', '1', '2016-02-16 23:35:30', '2016-02-21 16:21:12', 190, 0);`
