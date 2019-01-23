Welcome to the MuzixAppMockito wiki!
 @Test
    public void testDeleteUserSuccess()
    {
        Muzix savedMuzix=songRepository.save(muzix);
        songRepository.delete(savedMuzix);
        assertEquals("Optional.empty",songRepository.findById(savedMuzix.getSongid()).toString());
    }

    @Test
    public void testDeleteUserFailure()
    {
        Muzix savedMuzix=songRepository.save(muzix);
        songRepository.delete(savedMuzix);
        assertNotEquals("Not empty",songRepository.findById(savedMuzix.getSongid()).toString());
    }